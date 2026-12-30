# Vòng đời schema của tenant: tạo, user/role, sửa cấu trúc, UAT/PROD, xoá

> Ngày phân tích: 2026-11-12. Commit đã đọc: `com-service f781812` (28/10), `com-bff 4cd3033`, `acc-service a439f0d` (12/11), `acc-bff 11c70b7`, `ntfc-service d48bb70`, `clt-deployment 73db992`.
> Chỉ đọc source, config và tài liệu. **Không** chạy migration, SQL hay app. Mục ghi *(suy luận)* là kết luận từ code, chưa kiểm chứng trên môi trường thật.
>
> Viết tắt: `CS` = `clt-com/com-service`, `AS` = `clt-accounting/acc-service`, `AB` = `clt-accounting/acc-bff`, `DEP` = `clt-deployment`.
> Liên quan: [tenant-provisioning.md](tenant-provisioning.md) (luồng tạo tenant phía COM, trade-off schema vs database).

---

## 0. Trả lời nhanh 4 câu hỏi

| Câu hỏi | Trả lời ngắn |
|---|---|
| **Tạo tenant + thêm user/role thì schema được tạo ra sao (ví dụ ACC)?** | Schema chỉ được tạo **một lần**, lúc tạo tenant. COM tạo `saas_<co>` (24 bảng). ACC nhận Kafka `tenant.module_granted` và tạo `acc_<co>` trong **database riêng của ACC**: clone 595 bảng rỗng từ `saas_template_acc`, rồi seed dữ liệu công ty nếu có thông tin kế toán. Thêm user hay role **không tạo bảng hay schema nào**, chỉ thêm dòng vào các bảng của COM. **ACC không biết gì về user mới.** |
| **Sửa hoặc thêm một table thì làm thế nào?** | Viết **TypeORM migration** idempotent, **tự lặp qua mọi schema tenant và cả schema template**. Template là nguồn clone cho tenant sau này. Đồng thời cập nhật file SQL baseline để dựng môi trường mới. Không có `synchronize`, và cũng không có cách chạy migration riêng cho từng schema. |
| **Trên UAT và PROD thì hoạt động thế nào?** | CI chỉ build và push image. Deploy làm **tay qua SSH**. **Container tự chạy `yarn migration:run:prod` mỗi lần khởi động**, nên deploy đồng nghĩa với migrate. UAT và PROD là hai host app và hai Postgres riêng. Quy trình không có bước backup trước khi migrate; backup chạy hằng đêm, dump nguyên DB, lưu trên cùng máy. |
| **Xoá tenant thì schema có bị xoá không?** | **Không.** Không có API xoá tenant, và không có `DROP SCHEMA` ở bất kỳ service nào. Chỉ có thể **deactivate**: chặn login, thu hồi refresh token. `saas_<co>`, `acc_<co>`, các dòng trong `public` và dữ liệu NTFC vẫn còn nguyên. |

---

## 1. Dữ liệu của một tenant nằm ở đâu

```
Postgres host (mỗi môi trường một host riêng ở UAT/PROD)
├── DB COM  (saas_com_dev_v2 | saas_com_test | saas_com_uat | saas_com_prod)
│   ├── public            ← com_co, com_acc_mnu, com_usr (bản bóng), com_mst_cd/com_sub_cd (co_id),
│   │                       com_auth_tkn, com_evnt_otbx, com_adt_log, com_typeorm_migrations
│   ├── saas_template_com ← khuôn 24 bảng, không có dữ liệu
│   ├── saas_<co>         ← 24 bảng: com_usr (bản chính), com_role, com_usr_role, com_acc_role(_btn),
│   │                       com_emp, adm_orz, com_use_exch, danh mục hành chính, com_evnt_otbx…
│   └── ntfc              ← schema chung của NTFC, mọi bảng có cột co_cd
├── DB ACC  (INFOERP | saas_acc_test | saas_acc_uat | saas_acc_prod)
│   ├── public            ← consumed_events, migrations_table
│   ├── saas_template_acc ← khuôn 595 bảng + master data partition '0000000000' (46.989 dòng)
│   └── acc_<co>          ← 595 bảng clone
└── (file-service)        ← bucket {project}-{co_cd}-bucket
```

Nguồn: `CS/config/*.json`, `AS/config/*.json` (`DB_NAME`, `DB_TEMPLATE_*`), `DEP/scripts/db-backup.sh:14-15`, `AS/DEPLOYMENT.md:8-10`.

---

## 2. Tạo tenant → schema ACC được tạo ra sao

### 2.1 Ai kích hoạt

1. Platform operator tạo tenant trên COM. Từ commit `59bafbd`, gRPC `CreateCompany` đã gọi `assertPlatformOperator` (`CS/src/module/companies/grpc-company.controller.ts:55`).
2. COM clone `saas_<co>`, rồi trong cùng transaction ghi outbox `tenant.module_granted` (payload: `coCd, coNm, modules[], accounting?`). Chi tiết ở [tenant-provisioning.md](tenant-provisioning.md) mục 3.
3. Job outbox đẩy event lên Kafka `clv.<env>.com.tenant`, tối đa 10 giây sau commit.
4. `acc-service` consume: chỉ nhận event có `srcMdlCd = 'com'`, và chỉ xử lý `tenant.module_granted` (→ `provision`) cùng `tenant.profile_updated` (→ `syncProfile`) (`AS/src/infrastructure/kafka/kafka.service.ts:59-83`). Consumer bật bằng `ACC_TENANT_CONSUMER_ENABLED=true` (đang `true` ở cả 4 môi trường).

### 2.2 Phase 1: dựng schema (`AS/.../acc-tenant-provision.service.ts:43-113`)

Chạy trong **một transaction** riêng, trên một `pg.Client` admin:

| Bước | Làm gì |
|---|---|
| a | Kiểm `public.consumed_events` theo `eventId` (idempotency) |
| b | `CREATE SCHEMA "acc_<co>"` nếu chưa có. Tên schema = `acc_` + chữ thường, chỉ `[a-z0-9_]` (`AS/src/utils/schema.util.ts`) |
| c | Lặp `pg_tables` của `saas_template_acc` → `CREATE TABLE IF NOT EXISTS … (LIKE … INCLUDING ALL)` |
| d | Cài trigger `AC_EXCH_MNGSUM_T`, vì `LIKE` không copy trigger |
| e | Copy **dữ liệu** của đúng một bảng: `AC_SYS_VOUCHER_CATEGORY` |

Sau Phase 1, schema có 595 bảng, **tất cả rỗng** trừ `AC_SYS_VOUCHER_CATEGORY`. Số bảng theo tiền tố (đếm từ `AS/scripts/saas_template_acc.sql`):

| Tiền tố | AC | SY | MA | PM | SH | MF | HR | khác |
|---|---|---|---|---|---|---|---|---|
| Số bảng | 272 | 141 | 41 | 34 | 15 | 12 | 12 | ~68 |

Template là bản clone đầy đủ mọi bảng của schema legacy `DVUSER` (InfoERP), nên tenant nhận cả những bảng ACC chưa dùng tới.

### 2.3 Phase 2: seed bộ dữ liệu công ty (`acc-tenant-provision.service.ts:115+`)

- **Điều kiện:** payload có `accounting` hợp lệ: `acctTypeCd ∈ {200, 133, 88, 99}`, `stDt`/`endDt` dạng `YYYYMMDD` (`AS/src/domains/company/company-defaults.util.ts:22-35`). Không đạt thì chỉ đánh dấu consumed: **schema có nhưng không có công ty và năm tài chính**.
- Chạy với `usrId = <coCd>_admin`. Đã có company hoặc năm tài chính thì bỏ qua.
- `companyService.createCompany` ghi `SH_CORP_T` và `AC_PRDNO_T` (năm tài chính). Mặc định: `corpCode` = năm đăng ký, `prdno` = `stDt.slice(2,4)`.
- `company-provision.repository.ts:110-151`:
  1. `AC_ORGZT_T`: 2 cấp tổ chức (công ty + "Trụ sở chính").
  2. Clone `AC_GROUP` (7 dòng) và `AC_MENU_USER_GROUP` (6.285 dòng).
  3. `SY_SYS_USER_CORP` + `AC_USER_GROUP` cho `<coCd>_admin` (nhóm admin `ACC_ADMIN_GROUP_ID`).
  4. Copy khoảng 30 bảng cấu hình từ partition seed (`INSERT … SELECT FROM "<SEED_SCHEMA>".t WHERE MEMB_BUSNPERS_NO='0000000000'`): hệ thống tài khoản `AC_ACC_SBJ_T`, bút toán chuẩn, `SY_ENV_SET_T`, `SY_BANK_T`, thuế suất, `SY_EXGR`, các bảng HR_*…
  5. `AC_APPRV_NM_T`, rồi xoá các tài khoản con 6278/6418/6428.
- **Ảnh hưởng của `acctTypeCd`:** `SY_EXGR` và `AC_APPRV_NM_T` clone theo chế độ (88 có nhánh riêng). `AC_ACC_SBJ_T` clone **tất cả** chế độ, lúc đọc mới lọc theo `ACCT_TYPE_CD`.
- Phân vùng dữ liệu bên trong schema: `MEMB_BUSNPERS_NO = coCd` (ngoại lệ: `clt` → `8888888888`, `clv` → `8045661300`; `AS/src/utils/legacy-tenant.util.ts:9-10,28`) kết hợp `CORP_CODE` (mã data set, đến từ header `x-corp-code`).

### 2.4 Master data không copy mà đọc chéo schema

`AS/src/constants/seed.constants.ts:17-41`: master data (46.989 dòng ở partition `0000000000`) **ở lại trong template**. Khoảng 18 repository `UNION` hoặc đọc thẳng từ `SEED_SCHEMA` lúc chạy (ví dụ `common-code.repository.ts:77`). Hệ quả:
- Template và mọi `acc_<co>` **bắt buộc nằm cùng database**.
- Role của app phải có `USAGE/SELECT` trên template.
- Sửa master data trong template ảnh hưởng **mọi tenant ngay lập tức**.

### 2.5 Điều cần lưu ý

- **ACC không kiểm `modules[]`** (`AS/.../domain-event.envelope.ts:3-19` không có field này). Mọi tenant, kể cả tenant không mua ACC, đều có `acc_<co>` 595 bảng rỗng. COM lại phát `module_granted` mỗi lần lưu grant.
- Consumer **không có DLT**: lỗi quá `KAFKA_MAX_ATTEMPTS` lần thì bỏ qua message. Phase 1 commit riêng, nên có thể còn lại schema nhưng chưa seed.
- Header `saas_template_acc_data.sql` ghi "tenant creation copies this partition", **sai so với code** (thực tế đọc chéo). Comment `legacy-tenant.util.ts:21-24` cũng lỗi thời.

---

## 3. Thêm user và role trong tenant

### 3.1 Phía COM: chỉ thêm dòng, không tạo bảng

| Hành động | Ghi vào | Nguồn |
|---|---|---|
| Tạo user thường (`POST /api/com/users`) | Kiểm giới hạn (đếm **mọi** dòng `saas_<co>.com_usr`, kể cả inactive) → `public.com_usr` bản bóng (`usr_pwd=''`) → `saas_<co>.com_usr` (bcrypt) → `saas_<co>.com_usr_role` → outbox `user.created` trong `saas_<co>.com_evnt_otbx` → link đặt mật khẩu (`public.com_auth_tkn`) | `CS/src/module/admin-users/admin-user.service.ts:309-597`; `tenant-limit.service.ts:108-115` |
| Tạo user từ màn Nhân viên | Như trên, nhưng role lấy từ common code `EMP_ACCT_ROLE` (WEB/MOB). Bản bóng ở đây **lưu cả hash**. Chỉ phát `user.created` khi có email | `CS/src/module/employees/employee-user.service.ts:444-554` |
| Tạo owner (`POST /api/com/admin-users`, chỉ platform operator) | `public.com_usr` với `is_adm=true`, `com_co.co_adm`, `saas_<co>.com_usr`, gán role `SYS_ADMIN` | `admin-user.service.ts:620-765` |
| Tạo role | Kiểm giới hạn role → `saas_<co>.com_role` → outbox `role.created` | `CS/src/module/roles/role.service.ts:98-177` |
| Gán quyền menu/nút cho role | `saas_<co>.com_acc_role(acc_id, role_id, act_flg)` tham chiếu `public.com_acc_mnu.acc_id`; `saas_<co>.com_acc_role_btn(acc_role_id, btn_id, use_flg)` | `access-role.service.ts`, `access-role-button.service.ts` |

Ràng buộc: không thể gán role `SYS_ADMIN` (`is_adm`) qua màn user thường (`admin-user.service.ts:442-453`). Role `is_adm` không sửa và không xoá được.

*(Suy luận)* Nhánh tạo user của tenant **không nằm trong một transaction**, chỉ có bù trừ tay cho bản bóng. Vì vậy có thể xảy ra trường hợp đã có event `user.created` nhưng chưa có `com_usr_role`.

### 3.2 Phía ACC: không biết gì về user mới

- **Không có consumer** cho `user.created`, `user.updated` hay `role.*`. Cũng không có cơ chế tự tạo user khi truy cập lần đầu.
- Trong `acc_<co>`, chỉ `<coCd>_admin` (và người bấm "tạo data set" trên UI) có dòng trong `SY_SYS_USER_CORP` và `AC_USER_GROUP`. Các bảng `AC_GROUP`, `AC_MENU_USER_GROUP`, `AC_USER_GROUP` **không được đọc ở đâu để phân quyền**.
- ACC lưu `usrId` (lấy từ JWT) vào cột `INSERT_ID` của chứng từ. Tên hiển thị được hỏi lại COM qua gRPC `getUserList`, mỗi lần tối đa 100 id (`AS/src/infrastructure/grpc/com-client/com-admin-user.client.ts`).

### 3.3 Ai kiểm tra quyền vào màn hình và API của ACC

| Tầng | Kiểm gì | Nguồn |
|---|---|---|
| acc-fe | Ẩn/hiện menu theo role menus và tenant menus lấy từ COM (`/api/com/access-roles/*`) | `acc-fe/src/hooks/useMenuPermissions.ts` |
| acc-bff | **Chỉ** verify JWT RS256 (`RestAuthGuard`). Không kiểm role, URL hay module | `AB/src/app.module.ts:259-261`; `AB/src/auth/jwt-auth.service.ts` |
| acc-service | `GrpcJwtGuard`: JWT hoặc `x-service-token`. Không kiểm role | `AS/.../grpc-jwt.guard.ts:42-75` |

*(Suy luận)* Phân quyền theo role trong ACC hiện **chỉ có ở frontend**. Một user đã đăng nhập của tenant có thể gọi thẳng API ACC mà role của họ không được cấp, và ranh giới duy nhất ở backend là tenant lấy từ JWT. Tương tự, khi module ACC hết hạn hoặc bị thu hồi, backend ACC vẫn phục vụ nếu được gọi trực tiếp.

### 3.4 Request tìm đúng schema thế nào

`AS/src/infrastructure/interceptors/user-context.interceptor.ts` lấy `usrCoCd` từ JWT, rồi `TenantDataSourceManager` (`tenant-datasource.manager.ts`) cấp **một DataSource riêng cho mỗi schema** (`search_path=acc_<co>`, tối đa 3 connection, cache LRU 30 tenant, TTL 10 phút) và mở một transaction cho mỗi request. Khác với COM: COM dùng một pool chung và ghép chuỗi `${schema}.table`.

---

## 4. Sửa một bảng hoặc thêm bảng mới

### 4.1 Nền tảng chung của cả COM và ACC

| | COM | ACC |
|---|---|---|
| Công cụ | TypeORM migration, `synchronize: false`, `migrationsRun: false` | Như COM |
| Thư mục | `CS/src/database/migrations/` (69 file) + `shared/` cho helper | `AS/src/infrastructure/postgresql/migrations/` (9 file) + `helpers/` |
| DataSource CLI | `CS/src/database/data-source.ts` (`search_path=DB_SCHEMA ?? public`) | `AS/.../datasource/app-datasource.ts` |
| Bảng ghi lịch sử migration | `public.com_typeorm_migrations`, **một bảng cho cả DB** | `migrations_table` trong `public`, một bảng cho cả DB; `migrationsTransactionMode: 'each'` |
| Lệnh | `migration:create`, `migration:generate`, `migration:run` (local), `migration:run:prod` (dist) | `migration:create`, `migration:run`, `migration:run:prod`, `migration:revert` |
| Nguồn clone tenant mới | Schema **đang sống** `saas_template_com` trong DB | Schema **đang sống** `saas_template_acc` trong DB |
| File baseline cho môi trường mới | `CS/scripts/public_template_com.sql` (38 bảng `public`), `CS/scripts/saas_template_com.sql` (24 bảng, sinh lại từ UAT bằng `pg_dump`) | `AS/scripts/saas_template_acc.sql` (595 bảng), `saas_template_acc_data.sql` (56 bảng / 46.989 dòng) |

Không có lệnh "chạy migration cho tenant X". **Chính migration phải tự lặp qua các schema.** Script `migration:run:tenant` của COM là di sản của thời mỗi tenant một database.

### 4.2 Mẫu migration chuẩn

ACC (`AS/.../migrations/1791100000000-SalesInvoicePaymentTerm.ts`):

```ts
const rows = await queryRunner.query(`
  SELECT schema_name FROM information_schema.schemata
  WHERE schema_name = 'saas_template_acc' OR schema_name LIKE 'acc\\_%' ESCAPE '\\'`);
for (const { schema_name: schema } of rows) {
  if (!(await hasTable(schema, 'AC_TAX_H_T'))) continue;          // to_regclass
  await queryRunner.query(`ALTER TABLE "${schema}"."AC_TAX_H_T"
    ADD COLUMN IF NOT EXISTS "NUMBER_OF_DEBIT_DAY" text,
    ADD COLUMN IF NOT EXISTS "PAYMENT_TERM" text`);
}
```

COM (`CS/src/database/migrations/1717547905000-AddLastLoginDtToTenantSchemas.ts`): khối `DO $$ … FOR schema_rec IN SELECT schema_name … WHERE schema_name LIKE 'saas\_%' ESCAPE '\' LOOP … EXECUTE format('ALTER TABLE %I.com_usr ADD COLUMN IF NOT EXISTS …')`. Pattern `saas\_%` khớp cả `saas_template_com`.

Bảng chỉ thuộc `public` (ví dụ `1717551200000-CreateComAuthTkn.ts`): `CREATE TABLE IF NOT EXISTS public.com_auth_tkn …`.

### 4.3 Checklist khi sửa hoặc thêm bảng

1. **Xác định bảng thuộc đâu:** `public` (dùng chung) hay schema tenant.
2. **Viết migration idempotent:** `IF NOT EXISTS`, cột mới nullable hoặc có default. Bảng tenant thì lặp `saas\_%` (COM) hoặc `saas_template_acc` + `acc\_%` (ACC), và kiểm bảng có tồn tại trong schema đó không.
3. **Phải chạm cả template.** Tenant tạo sau này clone từ template đang sống trong DB. Nếu migration bỏ sót template, tenant mới sẽ thiếu cột hoặc bảng.
4. `LIKE … INCLUDING ALL` **không copy foreign key, trigger hay dữ liệu**. Trigger phải cài lại khi provision (ACC đang làm vậy với `AC_EXCH_MNGSUM_T`). Dữ liệu mặc định phải được seed trong code provision: `cloneTenantSchema` (COM) hoặc `company-provision.constants.ts` (ACC).
5. **Entity:** bảng tenant ở COM **không khai báo `schema`** và được truy cập bằng SQL thô `${schema}.table`. Bảng `public` thì khai báo `schema: 'public'`. ACC dùng `search_path` nên entity không cần schema.
6. **Cập nhật file baseline** (`*_template_*.sql`) để môi trường mới dựng đúng.
7. **`down()`:** nhiều migration lặp schema để `down()` rỗng. Hãy cân nhắc viết `down()` thật, nếu không thì ghi rõ là không revert được.
8. **Thêm menu cho trang mới:** sửa catalog `CS/src/database/seeders/*-menu-catalog.ts` rồi chạy seeder (tay), hoặc viết thành migration như `SeedCareerMatrixMenu`.

### 4.4 Cạm bẫy đang có trong code

| Cạm bẫy | Bằng chứng |
|---|---|
| Danh sách schema hardcode: migration chỉ áp cho một vài schema | `CS/.../1717548400000-AddComEmpToRemainingTenants.ts` chỉ `['public','saas_agoda']` |
| File baseline lệch so với migration | `saas_template_acc.sql` **không có** `AC_BOOK_LOCKED_LOG_T`; `_data.sql` không có `AC_SYS_VOUCHER_CATEGORY` |
| Môi trường mới: app khởi động **trước** khi nạp template → migration chạy trên 0 schema nhưng vẫn bị đánh dấu "đã chạy" → template nạp sau thiếu thay đổi *(suy luận)* | Một bảng migration cho cả DB + container tự migrate lúc start |
| Migration hardcode `'saas_template_acc'`, trong khi runtime cho đổi qua `DB_TEMPLATE_ACC` | `1791100000000-SalesInvoicePaymentTerm.ts` |
| Helper `for-each-schema.ts` của ACC đã viết nhưng **chưa migration nào dùng**; doc mà nó tham chiếu không tồn tại | `AS/.../migrations/helpers/for-each-schema.ts` |
| Hai cặp migration ACC trùng timestamp | `1758600000000-*`, `1791000000000-*` |
| N tenant thì migration lặp N lần. COM mặc định chạy mọi migration đang chờ trong **một transaction** → thời gian khởi động và lock tăng theo số tenant *(suy luận)* | `CS/src/database/data-source.ts` không đặt `migrationsTransactionMode` |

---

## 5. UAT và PROD hoạt động ra sao

### 5.1 Môi trường

| | dev | test | uat | prod |
|---|---|---|---|---|
| Nhánh | `develop` | `test` | `uat` | `production` |
| CI | build + deploy tự động | build + deploy tự động | **chỉ build + push image** | **chỉ build + push image** |
| Deploy | CI SSH | CI SSH | **tay**: `ssh clt_uat`, `docker compose pull`, `up -d --force-recreate <svc>` | **tay**: `ssh clt_prod`, như UAT |
| Host / Postgres | dev và test **dùng chung** | (chung với dev) | host app + Postgres riêng | host app + Postgres riêng |
| DB COM | `saas_com_dev_v2` | `saas_com_test` | `saas_com_uat` | `saas_com_prod` |
| DB ACC | `INFOERP` | `saas_acc_test` | `saas_acc_uat` | `saas_acc_prod` |
| Kafka prefix | `clv.dev` | `clv.test` | `clv.uat` | `clv.prod` |

Nguồn: `CS/deployment/.gitlab-ci-release.yml:1-26`, `DEP/docs/deploy-ssh.md`, `DEP/docs/migration-uat.md:3`, `migration-prod.md:3`, `config/*/shared.json`. CI không deploy được UAT/PROD vì runner không route được tới hai host này.

### 5.2 Migration lên UAT/PROD

**Container tự migrate mỗi lần khởi động:**

```dockerfile
# CS/deployment/Dockerfile.dev:38  và  AS/deployment/Dockerfile.dev:37
CMD ["sh", "-c", "yarn migration:run:prod && yarn start:prod"]
```

(Commit `273a572`, 2026-08-06: "run pending migrations before the service starts". `com-bff` không chạy migration.)

Quy trình trong `DEP/docs/migration-uat.md` và `migration-prod.md`:

1. `ssh` vào host, `cd /opt/saas-<env>`.
2. Cách mặc định: pull image mới → `docker compose up -d <svc>` → migration tự chạy → xem log.
3. Muốn chạy riêng: `docker compose run --rm --no-deps <svc> yarn migration:run:prod`. Thứ tự: **acc-service → com-service → ntfc-service → sale-service**, sau đó file-service `migrate-tenants.js`. Rồi `restart`.
4. Kiểm tra: `npx typeorm migration:show -d <datasource>` (`[X]` = đã chạy).
5. Rollback: `npx typeorm migration:revert`, mỗi lần một migration. Với migration lặp schema mà `down()` rỗng thì revert không hoàn tác gì.

Thứ tự deploy nhiều service (bên được gọi trước): file-service → com-service → ntfc-service → acc-service → sale-service → com-bff → … (`DEP/docs/deploy-ssh.md:54`).

**Mâu thuẫn trong tài liệu:** README của com-service có mục "Hard rule — never auto-run SQL", trong khi Dockerfile tự chạy migration. Header của `public_template_com.sql` xác nhận "the only automated DB step is `yarn migration:run:prod`". Thực tế: **mọi lần deploy hay restart đều chạy migration đang chờ.**

### 5.3 Backup và mật khẩu DB

- `DEP/scripts/db-backup.sh`: cron nửa đêm, chỉ cho `uat|prod`. `pg_dump -Fc` **nguyên từng DB** (`saas_acc_*`, `saas_com_*`, `saas_sale_*`, `saas_hrm_*`), giữ 14 ngày, **trên cùng máy** với stack. Không tách theo tenant; không có tài liệu restore.
- Quy trình migrate **không có bước backup trước**.
- PROD: `DB_PASSWORD='enc:…'` (AES-256-GCM) trong `/opt/saas-prod/secrets/db.env`, service tự giải mã trong `src/config/load.ts`. Key AES hardcode trong code nên chỉ chống lộ khi đọc lướt file. UAT vẫn để mật khẩu dạng thường trong `config/uat/shared.json`.
- CI kiểm `data-source.ts` có `import '../config/load'` ở dòng đầu. Thiếu dòng đó thì process migration (chạy ngoài `main.ts`) sẽ chạy với config rỗng.

### 5.4 Dựng môi trường mới *(ghép từ nhiều tài liệu, chưa có runbook chính thức)*

1. Tạo DB COM, DB ACC và role cho app.
2. COM: `public_template_com.sql` → `saas_template_com.sql` → seed `scripts/uat-master-data` (common code hệ thống, master menu).
3. ACC: `saas_template_acc.sql` → `saas_template_acc_data.sql` → `create-consumed-events.sql` → GRANT. Các script seed thêm (`seed-ac-location.sql`, `seed-voucher-categories.sql`…) **không có trong DEPLOYMENT.md**.
4. **Sau đó mới** khởi động container. Lúc này migration chạy và áp lên các template.
5. Tạo platform operator / `SUPER_ADMIN`. *(Chưa thấy tài liệu: `DATABASE-INIT.md` được README tham chiếu nhưng không tồn tại.)*

### 5.5 Cờ cấu hình liên quan tenant

| Cờ | dev | test | uat | prod |
|---|---|---|---|---|
| `COM_OUTBOX_PUBLISH_ENABLED` | true | true | true | true |
| `ACC_TENANT_CONSUMER_ENABLED` | true | true | true | true |
| `HRM_EMPLOYEE_SYNC_ENABLED` | không có (= tắt) | không có | không có | không có |
| `DB_TEMPLATE_COM` / `DB_TEMPLATE_ACC` | `saas_template_com` / `saas_template_acc` | như dev | như dev | như dev |

---

## 6. Xoá tenant

### 6.1 Không có chức năng xoá

- COM: không có RPC hay REST xoá company. `company.proto` chỉ có Get/Create/Update/Search. Không có `DROP SCHEMA`. Không có event `tenant.deleted` hay `tenant.deactivated`.
- ACC: không có code `DROP SCHEMA` hay deprovision. `deleteCompany` của ACC chỉ **xoá một data set** (`MEMB_BUSNPERS_NO`, `CORP_CODE`) bên trong schema (`AS/.../company-provision.repository.ts:415-469`).
- NTFC: không xử lý gì; các dòng theo `co_cd` còn mãi.

### 6.2 Có gì thay thế: deactivate (`use_flg = false`)

| Thay đổi | Không thay đổi |
|---|---|
| Thu hồi refresh token của tenant (`company.service.ts:886-888`) | Schema `saas_<co>` và `acc_<co>` cùng toàn bộ dữ liệu |
| Login trả `TENANT_INACTIVE` | Access token đang hiệu lực vẫn dùng được tới khi hết hạn (tối đa 5 phút) |
| Không tạo được owner mới | Các dòng trong `public`, NTFC, bucket |
| Outbox publisher bỏ qua schema của tenant inactive (event còn tồn sẽ không bao giờ được gửi) | ACC không biết tenant đã inactive |
| Ghi audit `DEACTIVATE` | |

**Thu hồi module** (`com_acc_mnu.use_flg=false` hoặc hết `vld_to`): menu biến mất, `CheckUserPermission` của COM chặn. Nhưng `acc_<co>` vẫn còn, và backend ACC không kiểm module.

**Xoá user:** owner thì xoá mềm (bắt buộc còn ít nhất 1 owner). User của tenant thì **xoá cứng** dòng trong `saas_<co>`, nhưng giữ bản bóng trong `public`. Cả hai đều phát `user.deactivated`.

### 6.3 Muốn xoá hẳn một tenant thì phải dọn những đâu *(chưa có script, phải làm tay)*

| Nơi | Dọn gì |
|---|---|
| DB COM · `public` | `com_co`, `com_acc_mnu` (`co_cd`), `com_usr` + `com_usr_role` (`usr_co_cd`), `com_mst_cd`/`com_sub_cd` (`co_id`), `com_sys_cfg`, `com_auth_tkn`, `com_evnt_otbx`, `com_adt_log` (các dòng về tenant) |
| DB COM | `DROP SCHEMA saas_<co> CASCADE` |
| DB COM · `ntfc` | Mọi bảng `ntfc_*` theo `co_cd` |
| DB ACC | `DROP SCHEMA acc_<co> CASCADE`; `public.consumed_events` của tenant (tuỳ chọn) |
| file-service | Bucket `{project}-{co_cd}-bucket` |
| HRM, SALE | Chưa xác minh (repo không có trong workspace) |
| Backup | Bản dump 14 ngày gần nhất vẫn còn dữ liệu tenant |

Muốn có chức năng xoá chuẩn thì cần: event `tenant.deleted` qua outbox, consumer ở từng module tự dọn phần của mình, một cơ chế đối soát, và cân nhắc giai đoạn "xoá mềm, chờ N ngày rồi mới drop" cho an toàn.

---

## 7. Rủi ro và đề xuất

| Mức | Vấn đề | Đề xuất |
|---|---|---|
| Cao | Phân quyền ACC chỉ có ở frontend; backend chỉ kiểm JWT | Thêm `PermissionGuard` ở acc-bff gọi COM `CheckUserPermission` (giống com-bff), hoặc kiểm `allowedUrls`/module trong token |
| Cao | Không có bước backup trước migration, trong khi container tự migrate lúc start | Backup (hoặc ít nhất `pg_dump -n` các schema bị ảnh hưởng) trước khi deploy UAT/PROD; tách bước migrate khỏi CMD |
| Trung bình | Backup nằm cùng máy với stack | Chép ra nơi lưu trữ khác |
| Trung bình | ACC tạo schema cho tenant không mua ACC | Lọc `modules[]` trong consumer |
| Trung bình | Không có xoá tenant / runbook dọn dẹp | Thiết kế `tenant.deleted` + quy trình xoá mềm rồi drop |
| Trung bình | Baseline SQL lệch so với migration | Sinh lại baseline từ UAT sau mỗi đợt migration (đúng như header của `saas_template_com.sql` đề xuất), hoặc dùng migration làm nguồn duy nhất |
| Thấp | Migration lặp schema hardcode tên template, danh sách schema | Dùng helper `forEachSchema` chung, đọc tên template từ env |
| Thấp | Tài liệu lỗi thời: README "never auto-run SQL", README com-service mô tả DB-per-tenant, `DATABASE-INIT.md` không tồn tại, header `_data.sql` | Cập nhật tài liệu |

### Cập nhật so với các ghi chú trước

- **Đã được sửa** (commit `59bafbd`, 2026-10-19): gRPC `CreateCompany`, `UpdateCompany` và các RPC đổi/reset mật khẩu admin đã gọi `assertPlatformOperator`. Rủi ro "đổi mật khẩu chéo tenant" và "gRPC không kiểm operator" trong [com-spec-vs-code.md](com-spec-vs-code.md) và [tenant-provisioning.md](tenant-provisioning.md) không còn đúng với code hiện tại.
- **Vẫn còn:** `TENANT_CODE_PATTERN = /^[a-zA-Z0-9_-]+$/` cho phép dấu `-` trong khi `getSchemaByUsrCoCd` bỏ ký tự này (`CS/src/utils/constants.ts:26`, `CS/src/module/shared/helper.ts`).

---

## 8. Chưa xác minh được

- Số tenant và số schema thực tế trên UAT/PROD; thời gian chạy migration lặp schema ở quy mô đó.
- HRM (`hr-x-core`), SALE và file-service xử lý tenant thế nào (repo không có trong workspace).
- Script `saas_sync_config`, `saas_backup_install` (repo `deploy-local` nằm ngoài workspace).
- Job dọn dữ liệu cũ của NTFC (pg-boss) có tồn tại không.
- Cách bootstrap `SUPER_ADMIN` trên môi trường mới.
