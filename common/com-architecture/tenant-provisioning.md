# Luồng tạo tenant mới & trade-off schema-per-tenant vs database-per-tenant

> Ngày phân tích: 2026-10-26. Nguồn: đọc source `clt-com`, `clt-accounting/acc-service`, `clt-ntfc/ntfc-service`, `clt-deployment`, git history.
> **Không chạy** test/app/DB. Các mục ghi *(suy luận)* là kết luận từ code, chưa kiểm chứng runtime.
>
> Viết tắt: `S` = `clt-com/com-service/src`, `B` = `clt-com/com-bff/src`, `A` = `clt-accounting/acc-service/src`, `N` = `clt-ntfc/ntfc-service/src`.

---

## 1. Tóm tắt

- **Không có luồng tự đăng ký.** Tenant chỉ được tạo bởi **platform operator** (user thuộc công ty `SUPER_ADMIN`) qua wizard trên com-fe → `POST /api/com/companies`.
- Phía COM chạy **một transaction PostgreSQL duy nhất**: lưu `com_co`, cấp menu, `CREATE SCHEMA saas_<co>` + clone 24 bảng từ template, seed dữ liệu, tạo 2 role, tạo owner `<co>_admin`, ghi outbox. Lỗi ở bất kỳ bước DB nào → rollback toàn bộ (DDL của Postgres cũng rollback được).
- Những gì **nằm ngoài** transaction: bucket/folder lưu trữ (lỗi chỉ log), audit log (ghi sau commit), và toàn bộ phần của module khác.
- Sau commit, job outbox (mỗi 10 giây) đẩy `tenant.module_granted` và `user.created` lên Kafka:
  - **acc-service** tạo schema `acc_<co>` trong **database riêng của ACC** (clone 595 bảng) và seed bộ dữ liệu kế toán.
  - **ntfc-service** lưu hồ sơ người nhận và gửi email chào mừng có link đặt mật khẩu.
  - **hr-x-core** nhận tenant có module HRM (repo không có trong workspace).
- COM đã chuyển từ **database-per-tenant → schema-per-tenant** ngày **2026-07-20** (commit `5442c8a`). Trong hệ thống hiện có **3 mô hình multi-tenant chạy song song** (COM, ACC, NTFC), là ví dụ thực tế tốt cho phần trade-off ở mục 6.

---

## 2. Bức tranh tổng

```mermaid
sequenceDiagram
    autonumber
    actor OP as Platform operator
    participant FE as com-fe
    participant BFF as com-bff
    participant SVC as com-service
    participant PG as PostgreSQL (DB COM)
    participant JOB as OutboxPublisherJob
    participant K as Kafka
    participant ACC as acc-service (DB ACC)
    participant NT as ntfc-service

    OP->>FE: Wizard 4 tab (thông tin, module/menu, limit, kế toán)
    FE->>BFF: POST /api/com/companies + Bearer
    BFF->>BFF: AuthGuard → VerifyToken, PlatformOperatorGuard
    BFF->>SVC: gRPC CreateCompany (+ metadata x-accounting-init)
    SVC->>SVC: GrpcJwtGuard, ValidationPipe, @Transactional BEGIN
    SVC->>PG: com_co, com_acc_mnu
    SVC->>PG: CREATE SCHEMA saas_<co> + LIKE template (24 bảng)
    SVC->>PG: seed tiền tệ, danh mục hành chính
    SVC->>PG: outbox tenant.module_granted (public)
    SVC->>PG: role SYS_ADMIN + DEFAULT, common code
    SVC->>PG: owner <co>_admin (public + tenant), outbox user.created
    SVC-->>SVC: bucket + folder (ngoài DB, lỗi chỉ log)
    SVC->>PG: COMMIT
    SVC-->>BFF: co
    BFF-->>FE: 200 company
    loop mỗi 10 giây
        JOB->>PG: đọc com_evnt_otbx (public + từng saas_*)
        JOB->>K: publish clv.<env>.com.tenant / .com.user
    end
    K->>ACC: tenant.module_granted
    ACC->>ACC: CREATE SCHEMA acc_<co> + clone 595 bảng, seed kế toán
    K->>NT: user.created
    NT->>NT: upsert hồ sơ + email chào mừng (link đặt mật khẩu 24h)
```

---

## 3. Chi tiết từng bước

### 3.1 Frontend & BFF

| Bước | Làm gì | Bằng chứng |
|---|---|---|
| UI | Màn tenant-management nằm ở repo **com-fe** (tách khỏi acc-fe ngày 2026-10-20; không có trong workspace). Spec mô tả wizard 4 tab: thông tin công ty, module + ngày hiệu lực + menu, limit user/role, chế độ kế toán | `acc-spec-kit/specs/002-.../tenants-management/quan-ly-tenants/spec.md` |
| Route | `POST /api/com/companies`, guard `AuthGuard` → `PermissionGuard` → `PlatformOperatorGuard` (scope `SUPER_ADMIN`) | `B/presentations/companies/companies.controller.ts:39-40, 84-96` |
| Map payload | Tách `accounting` ra khỏi body; chuẩn hoá ngày của menu bằng `normalizeMenuActDates` | `companies.controller.ts:88-95` |
| Gọi gRPC | `accounting` **không có trong proto** → gửi qua gRPC metadata `x-accounting-init` (JSON) | `B/presentations/companies/companies.service.ts:52-66` |
| Validate | `CreateCompanyInputDto` có decorator (`@IsEmail`, `@Min(1)`, regex mã) nhưng controller **không có `ValidationPipe`** và app không có global pipe → BFF không validate *(suy luận)*. Validation thật chạy ở com-service | `B/presentations/companies/dto/companies.dto.ts:95+` |

### 3.2 Cổng gRPC của com-service

| Bước | Làm gì | Bằng chứng |
|---|---|---|
| Guard | `GrpcJwtGuard`: verify JWT RS256 (hoặc service token). **Không kiểm `SUPER_ADMIN`** ở tầng này; chỉ BFF chặn | `S/module/companies/grpc-company.controller.ts:31-33` |
| Validate | `ValidationPipe` + `CreateCompanyDTO` | `grpc-company.controller.ts:37-38` |
| Transaction | `@Transactional()` (typeorm-transactional). Thư viện patch cả `DataSource.prototype.query` → **SQL thô cũng đi chung transaction** | `grpc-company.controller.ts:40`; `node_modules/typeorm-transactional/dist/common/index.js:68-78` |
| Kế toán | `parseAccountingInit(request.accounting) ?? parseAccountingInitFromMetadata(metadata)` | `grpc-company.controller.ts:45-46` |
| Tenant context | `TenantSchemaInterceptor` đặt `UserContextStorage` theo `usrCoCd` của operator → schema `public` | `S/middlewares/tenant/tenant-schema.interceptor.ts` |

### 3.3 Bên trong transaction — `CompanyService.createCompanyItem`

`S/module/companies/company.service.ts:233-305`

| # | Bước | Ghi vào | Bằng chứng |
|---|---|---|---|
| 1 | Kiểm trùng **mã công ty / email công ty / mã số thuế** (không phân biệt hoa thường) và bắt buộc ≥1 menu | đọc `public.com_co` | `:236-263` |
| 2 | Kiểm `defLng` có trong `com_lng` | đọc `public.com_lng` | `:208-225, 265` |
| 3 | Lưu công ty; `co_cd` được **trim + UPPERCASE** | `public.com_co` | `:268-275` |
| 4 | Upsert grant menu kèm `vld_from` / `vld_to` (license theo menu) | `public.com_acc_mnu` | `:277-278, 307-350` |
| 5 | `provisionCompanyAccess` (mục 3.4) | nhiều bảng | `:279-283` |
| 6 | `provisionTenantStorage`: tạo bucket, gắn logo nháp → **lỗi chỉ log** | file-service (ngoài DB) | `:133-156, 286` |
| 7 | `provisionModuleFolders`: folder cho từng module → **lỗi chỉ log** | file-service | `:287, 411-422` |
| 8 | Audit `TENANTS / CREATE`. `AuditLogWriter` đợi commit rồi mới ghi (hàng đợi trong RAM, retry 3 lần) | `com_adt_log` | `:289-299`; `S/module/audit-log/audit-log.writer.ts:77-83` |

### 3.4 `AccessRoleService.provisionCompanyAccess`

`S/module/access-roles/access-role.service.ts:1087-1108`. Bỏ qua nếu là `SUPER_ADMIN`.

**a) `genDBForNewCompany` → `cloneTenantSchema`** (`company.service.ts:1037-1086`)
- Kiểm `TENANT_CODE_PATTERN = /^[a-zA-Z0-9_-]+$/` (`S/utils/constants.ts:26`).
- Template = `DB_TEMPLATE_COM || DB_TEMPLATE || 'saas_template_com'` (`:1047`, `constants.ts:22`).
- Nếu schema đã có → **chỉ phát lại `tenant.module_granted`** (dùng khi cấp thêm module sau này) (`:1063-1067`).
- Ngược lại:
  ```sql
  CREATE SCHEMA "saas_<co>";
  DO $$ ... FOR r IN SELECT tablename FROM pg_tables WHERE schemaname = '<template>' LOOP
    EXECUTE format('CREATE TABLE %I.%I (LIKE %I.%I INCLUDING ALL)', '<tenant>', r.tablename, '<template>', r.tablename);
  END LOOP; $$;
  ```
  `LIKE … INCLUDING ALL` copy cột, default, index, check constraint; **không copy foreign key và không copy dữ liệu** (`:1070-1081`; header của `clt-com/com-service/scripts/saas_template_com.sql:1-8`). Template gồm 24 bảng: nhóm định danh (`com_role`, `com_usr`, `com_usr_role`, `com_acc_role`, `com_acc_role_btn`, `com_mnu_ovr`, `adm_orz`, `com_emp`, `com_modi_log`, `com_adt_log`, `com_evnt_otbx`), tiền tệ (`com_use_exch`, `com_exch_rate`), 11 danh mục hành chính.
- Seed tiền tệ mặc định `VND, USD, KRW, JPY, CNY` vào `com_use_exch` (`:1145-1157`; `S/module/currencies/currency.constant.ts:113`).
- Seed danh mục hành chính: copy từ `public`, rỗng thì dùng bộ đóng gói sẵn (`:1088-1134`).
- **Ghi outbox `tenant.module_granted`** vào `public.com_evnt_otbx`. Payload gồm `coCd, coNm, coDmn, taxCd, coAddr, action:'INIT_TENANT_DB', modules[]` (tính bằng CTE đệ quy trên cây menu), và `accounting` nếu có (`:1159-1197, 391-409`).

**b) Role quản trị `SYS_ADMIN`** (`S/module/roles/role.service.ts:699-708`)
- `is_adm = true`, **chỉ được cấp menu của module COM** (`autoUpdateMenuForRole(..., {comModule:'only'})`, `access-role.service.ts:1012-1085`), kèm quyền nút (`autoAddRoleButtons`).

**c) Role `DEFAULT`** (`access-role.service.ts:1121-1135`)
- Nhận **mọi module đã mua trừ COM**.
- Seed common code `EMP_ACCT_ROLE` (WEB / MOB trỏ tới role DEFAULT) và `ORG_TP / DEPT` vào `public.com_mst_cd` / `com_sub_cd` theo `co_id` (`:1148-1226`).

**d) Owner `<co>_admin`** (`access-role.service.ts:1228-1251` → `S/module/admin-users/admin-user.service.ts:601-744`)
- Email = `co_eml` của công ty, hoặc placeholder `<co>_admin@<co>.com` nếu trống.
- Mật khẩu tạm 12 ký tự ngẫu nhiên (`:244-252`) + cờ `MUST_CHG_PWD` (`:659-661`).
- Ghi **2 dòng**:
  - `public.com_usr`: bản bóng, `usr_pwd = ''`, `is_adm = true`.
  - `saas_<co>.com_usr`: bản chính, có bcrypt.
- Cập nhật `com_co.co_adm`. Chặn nếu tenant đang inactive (`:616-618`).
- Phát hành link đặt mật khẩu (TTL 24 giờ, `S/module/auths/password-link.service.ts:13`) → **outbox `user.created`** trong `saas_<co>.com_evnt_otbx`.
- `autoAssignRoleForAdm`: gán SYS_ADMIN vào `saas_<co>.com_usr_role` (`:2182-2212`).

### 3.5 Ranh giới transaction

| Rollback cùng nhau (trong Postgres, cùng transaction) | Không rollback |
|---|---|
| `com_co`, `com_acc_mnu`, `CREATE SCHEMA` + 24 bảng, seed, role, `com_acc_role(_btn)`, common code, `com_usr` × 2, `com_usr_role`, `com_auth_tkn` (link), **outbox** | Bucket và folder trên file-service (orphan nếu commit thất bại) |
|  | Audit log: ghi **sau** commit, mất khi process chết |
|  | Mọi việc của ACC / NTFC / HRM: chạy bất đồng bộ, COM không biết kết quả |

Chính nhờ outbox nằm **trong cùng transaction** nên sự kiện chỉ tồn tại khi tenant thật sự được tạo. Đây đúng là mục đích của outbox pattern.

### 3.6 Sau commit: outbox → Kafka

`S/module/common-outbox/com-outbox-publisher.job.ts`
- `@Cron(EVERY_10_SECONDS, waitForCompletion)` (`:47-63`). Mỗi tick:
  1. Quét `public`.
  2. Quét **tuần tự từng schema `saas_*`** của công ty đang active (`:239-254`).
- Mỗi schema:
  - kiểm bảng có tồn tại không;
  - lấy `pg_try_advisory_lock` (`:82-91`);
  - đọc các dòng `pub_flg = false`, gom theo key `{co_cd}:{enty_id}`, publish theo thứ tự trong từng key;
  - lỗi thì tăng `rty_knt` (tối đa 10).
- Topic: `{KAFKA_TOPIC_PREFIX}.com.tenant` / `.com.user` (dev: `clv.dev.*`).
- Chỉ chạy khi `COM_OUTBOX_PUBLISH_ENABLED=true`.

### 3.7 Consumer downstream

**acc-service** (`A/infrastructure/kafka/*`, `acc-tenant-provision.service.ts`)
- Bật bằng `ACC_TENANT_CONSUMER_ENABLED` (`true` ở dev/test/uat/prod config). Subscribe regex `^{prefix}\..+`.
- **Không kiểm `modules[]`** → mọi tenant đều được tạo schema ACC, kể cả tenant chỉ mua HRM *(suy luận từ grep)*.
- **Phase 1** (transaction riêng):
  - kiểm `public.consumed_events` (idempotency);
  - `CREATE SCHEMA acc_<co>` + clone **595 bảng** từ `saas_template_acc` (`LIKE … INCLUDING ALL`);
  - copy dữ liệu `AC_SYS_VOUCHER_CATEGORY`.
- **Phase 2**:
  - Nếu payload có `accounting` hợp lệ (`acctTypeCd` ∈ 200/133/88/99, ngày `YYYYMMDD`) → seed `SH_CORP_T`, năm tài chính `AC_PRDNO_T`, tổ chức, nhóm quyền, clone spec theo chế độ kế toán, rồi ghi `consumed_events` trong cùng transaction.
  - Không có `accounting` → chỉ đánh dấu consumed. Tenant có schema ACC nhưng **chưa có năm tài chính**.
- Retry: 3 lần, đếm trong RAM, **không có DLT** → hết lượt thì bỏ qua message.
- Database: ACC dùng **DB riêng** (dev `INFOERP`, test `saas_acc_test`…), khác DB của COM (`saas_com_dev_v2`…), cùng Postgres host.

**ntfc-service** (`N/kafka/kafka.service.ts`)
- `user.created` → upsert hồ sơ + email `COM_USER_WELCOME` chứa `setPasswordLink` (`:243-245, 278-307`). Lỗi gửi mail chỉ log warn. Không dedupe theo eventId *(suy luận: redeliver có thể gửi lại)*.
- `tenant.*` → rơi vào pipeline ingest chung; không có rule thì dừng ở `RULE_NOT_FOUND`.
- Database: **cùng DB với COM**, schema chung `ntfc`, lọc theo cột `co_cd`.

**hr-x-core**: được mô tả là consumer `tenant.module_granted` có kiểm `"HRM"` (`S/module/common-outbox/com-outbox.types.ts:27-29`). Repo không có trong workspace.

### 3.8 Owner đăng nhập lần đầu

1. Mở email → link `RESET_PASSWORD_FE_URL?token=…` (24 giờ, dùng một lần).
2. Đặt mật khẩu → `ResetPassword`: kiểm policy, bcrypt, xoá cờ khoá, revoke session.
3. Login với `co_cd` + email/username → JWT `scope = TENANT`, `usrCoCd = <CO>`.
4. Menu: owner chỉ thấy **menu COM** (role SYS_ADMIN). Muốn dùng ACC thì owner phải tự gán role `DEFAULT` (hoặc role khác) cho chính mình. Spec Sprint 2 lại mong owner có sẵn nhóm Admin ACC.

---

## 4. Dữ liệu được tạo cho một tenant

| Nơi | Bảng / đối tượng |
|---|---|
| `public` (DB COM) | `com_co` (1), `com_acc_mnu` (N menu), `com_usr` bản bóng owner, `com_mst_cd` / `com_sub_cd` (`EMP_ACCT_ROLE`, `ORG_TP`), `com_auth_tkn` (link + `MUST_CHG_PWD`), `com_evnt_otbx` (`tenant.module_granted`) |
| `saas_<co>` (DB COM) | 24 bảng clone; `com_use_exch` (5 dòng), danh mục hành chính, `com_role` (2), `com_acc_role` / `com_acc_role_btn`, `com_usr` (owner), `com_usr_role`, `com_evnt_otbx` (`user.created`) |
| file-service | bucket `{project}-{co_cd}-bucket`, folder `<module>-<coCd>` |
| `acc_<co>` (DB ACC) | 595 bảng, `SH_CORP_T`, `AC_PRDNO_T`, tổ chức, quyền, spec kế toán; `public.consumed_events` |
| `ntfc` (DB COM) | `ntfc_usr_prof` cho owner |

---

## 5. Rủi ro và lỗi tiềm ẩn trong luồng

| Mức | Vấn đề | Bằng chứng |
|---|---|---|
| Cao *(suy luận)* | **Mã tenant có dấu `-` hợp lệ theo regex nhưng làm hỏng provisioning.** Clone tạo `"saas_abc-1"`, nhưng `autoUpdateMenuForRole` và `getSchemaByUsrCoCd` bỏ ký tự đặc biệt thành `saas_abc1`, còn `getTenantSchemaFromCompanyCode` dùng `saas_abc-1` không quote. Kết quả: "Schema does not exist" hoặc lỗi cú pháp → rollback | `S/utils/constants.ts:26`; `company.service.ts:1045`; `access-role.service.ts:1018-1026`; `S/module/shared/helper.ts:15-28`; `admin-user.service.ts:237-242` |
| Trung bình | gRPC `CreateCompany` chỉ cần JWT hợp lệ, **không kiểm `SUPER_ADMIN`** ở service. Ai gọi thẳng được gRPC bằng token tenant thì tạo được tenant | `grpc-company.controller.ts:31-50` |
| Trung bình | Consumer ACC/NTFC **không có DLT**; hỏng 3 lần là bỏ. Tenant có thể thiếu schema ACC mà không ai biết. Không có job đối soát | `A/infrastructure/kafka/kafka.service.ts:122-138` |
| Trung bình | ACC không lọc `modules[]` → schema `acc_<co>` rỗng cho tenant không mua ACC (595 bảng thừa) | `A/.../domain-event.envelope.ts:3-19` |
| Thấp | Bucket/folder tạo **trước commit** → bucket mồ côi nếu commit lỗi; lỗi bucket bị nuốt | `company.service.ts:133-156` |
| Thấp | Thiếu `accounting` → ACC không có năm tài chính; phải lưu lại grant kèm `accounting` để COM phát lại sự kiện | `A/.../acc-tenant-provision.service.ts:117-124` |
| Thấp | Tạo tenant với `useFlg = false` thất bại vì không tạo được owner cho tenant inactive | `admin-user.service.ts:616-618` |
| Thấp | DTO ở BFF có decorator nhưng không có `ValidationPipe` | `B/presentations/companies/companies.controller.ts` |

---

## 6. Schema-per-tenant vs Database-per-tenant

### 6.1 Lịch sử trong chính codebase này

| Ngày | Commit | Thay đổi |
|---|---|---|
| 2026-07-14 | `eb646cb` | Khởi tạo theo **DB-per-tenant**: `SELECT 1 FROM pg_database`, `CREATE DATABASE saas_<co> TEMPLATE "<DB_TEMPLATE>"`, `ALTER SCHEMA saas RENAME TO <co>`, mỗi tenant một DataSource |
| **2026-07-20** | **`5442c8a`** | **Chuyển sang schema-per-tenant**: `CREATE SCHEMA "saas_<co>"` + `CREATE TABLE … (LIKE … INCLUDING ALL)`; `TenantDataSourceManager` chỉ còn một DataSource dùng chung |
| 2026-07-28 | `854ff6e` | `TenantDataSourceManager` thành passthrough trả DataSource chính ("All services share the primary NestJS DataSource connection pool") |
| 2026-08-06 | `dd26826` | Thêm `TenantSchemaDataSourceManager`: DataSource theo schema (`max: 3`) cho các entity master data |
| 2026-08-07 | `3587a8b` (ntfc) | NTFC **bỏ schema-per-tenant** (`ntfc_<co>`) để chuyển sang **một schema chung + `co_cd`**, vì admin CLT cần truy vấn tổng hợp liên tenant |

Dấu vết còn sót lại của mô hình cũ:
- `const tenantDbName = \`saas_${schema}\`` → sinh chuỗi `saas_saas_<co>`, nhưng `getDataSource()` bỏ qua tham số này (`admin-user.service.ts:693, 2194`; `S/database/tenant-datasource.manager.ts:4-16`).
- README `com-service` vẫn mô tả `CREATE DATABASE … TEMPLATE`.
- Comment trong `S/database/data-source.ts`: "Tenant DBs (saas_<coCd>) have NO public schema… `DB_NAME=saas_sambu DB_SCHEMA=sambu yarn migration:run:tenant`".

Lý do được ghi trong code: không có commit message giải thích, nhưng có các comment sau.
- `audit-log.repository.ts:6-10`: mọi schema chung một DB thì truy vấn liên tenant chỉ cần "single round trip instead of one connection per tenant".
- `tenant-datasource.manager.ts:4-5`: dùng chung một connection pool.
- ACC (`A/constants/seed.constants.ts:27-38`): đọc master data cross-schema từ template thay vì copy 46.989 dòng vào mỗi tenant, nên **bắt buộc chung DB**.

### 6.2 Ba mô hình đang chạy cùng lúc trong CLT Office

| Module | Database | Cô lập tenant | Định tuyến |
|---|---|---|---|
| COM | `saas_com_<env>` (dùng chung với NTFC, file) | Schema `saas_<co>` + `public` | 1 pool chung; SQL thô `${schema}.table` |
| ACC | DB riêng (`INFOERP`, `saas_acc_<env>`) | Schema `acc_<co>` | DataSource theo schema, `search_path`, LRU 30, `max 3` connection mỗi tenant |
| NTFC | Chung DB với COM | **Một schema `ntfc`**, lọc theo cột `co_cd` | 1 pool; mọi query phải có `co_cd` |

### 6.3 So sánh

| Tiêu chí | Schema-per-tenant (COM hiện tại) | Database-per-tenant (COM trước 20/07) |
|---|---|---|
| **Tạo tenant** | `CREATE SCHEMA` + `CREATE TABLE … LIKE` chạy **trong transaction** → rollback sạch cùng `com_co`, role, user, outbox. Nhanh (24 bảng) | `CREATE DATABASE` **không chạy được trong transaction block**, và template DB **không được có session nào khác** đang kết nối. Rollback phải tự dọn (`DROP DATABASE`). Chậm hơn vì copy file |
| **Connection** | Một pool chung cho mọi tenant (`TenantDataSourceManager` passthrough) | Mỗi DB một pool → N tenant × pool size, nhanh chạm `max_connections`; cần LRU/đóng mở pool (như ACC đang phải làm với schema) |
| **Truy vấn liên tenant** (platform admin, audit, outbox, báo cáo) | Một câu SQL hoặc một connection, có thể `UNION` / `JOIN` qua schema | Phải fan-out N connection rồi gộp trong code; không `JOIN` chéo DB được (trừ khi dùng `dblink`/FDW) |
| **Migration** | Một lần chạy, lặp `saas_%` trong **một transaction** (ví dụ `1717547905000-AddLastLoginDtToTenantSchemas.ts`). Nhất quán, nhưng N lớn thì transaction dài và giữ lock trên mọi tenant cùng lúc | Chạy riêng từng DB (`DB_NAME=saas_x yarn migration:run:tenant`), dễ lệch phiên bản; bù lại có thể rollout dần từng tenant |
| **Cô lập & bảo mật** | Ranh giới chỉ là **chuỗi tên schema trong SQL**. Một chỗ ghép sai (`${schema}`), hoặc ba hàm tính tên schema khác nhau như hiện tại, là đọc/ghi nhầm tenant. Cùng DB user nên có quyền trên mọi schema | Connection mở vào DB nào chỉ thấy DB đó; tách DB user theo tenant dễ. Lỗi code khó làm rò dữ liệu chéo tenant hơn |
| **Noisy neighbour** | Chung `shared_buffers`, WAL, autovacuum, lock; một tenant nặng ảnh hưởng tất cả | Vẫn chung instance nếu cùng host, nhưng **dễ dời một DB sang server riêng** |
| **Backup / restore một tenant** | `pg_dump -n saas_x` được, nhưng restore đè lên DB đang chạy cần cẩn thận (FK, sequence). PITR là theo cả cluster | `pg_dump` / `pg_restore` / `DROP DATABASE` theo tenant đơn giản. PITR vẫn theo cluster |
| **Xoá tenant** | `DROP SCHEMA … CASCADE` + dọn các dòng trong `public` | `DROP DATABASE` (phải ngắt mọi connection) + dọn `public` |
| **Giới hạn quy mô** | Catalog phình theo *số bảng × số tenant*: COM 24 × N thì nhẹ; ACC **595 × N** (1.000 tenant ≈ 600 nghìn bảng) làm `pg_dump`, autovacuum, `information_schema` chậm. Publisher outbox quét tuần tự N schema mỗi 10 giây | Mỗi DB tốn overhead riêng (catalog, file); số DB lớn khó vận hành; pool là giới hạn chính |
| **Tuỳ biến theo tenant** | Có thể thêm cột riêng cho một schema, nhưng dễ "drift" so với template | Tương tự |
| **Khách hàng lớn / yêu cầu tách dữ liệu** | Phải tách bằng cách dump schema sang nơi khác | Tự nhiên: dời DB sang server hoặc region riêng |
| **Chi phí vận hành** | Thấp: một DB để monitor, backup, migrate | Cao hơn theo số tenant |

**Mô hình thứ ba (NTFC): shared schema + `co_cd`.** Rẻ nhất và tổng hợp liên tenant dễ nhất. Nhưng cô lập phụ thuộc hoàn toàn vào việc **mọi query đều có điều kiện `co_cd`**. Postgres Row-Level Security có thể ép buộc điều này ở tầng DB. Constitution của spec-kit cấm mô hình này cho module DB, chỉ cho phép ở các shared service.

### 6.4 Nhận định cho CLT Office

- Với COM (24 bảng, nhiều truy vấn liên tenant cho platform operator), chuyển sang schema-per-tenant là **hợp lý**: provisioning nằm trọn một transaction, chỉ cần một pool, outbox và audit quét được mọi tenant.
- Điểm yếu lớn nhất hiện tại không nằm ở mô hình mà ở **cách cài đặt ranh giới**:
  - tên schema được tính ở ít nhất 3 chỗ với 3 quy tắc khác nhau (lỗi dấu `-`);
  - SQL ghép chuỗi `${schema}.table` ở rất nhiều nơi;
  - không có lớp phòng thủ thứ hai.
- Với ACC (595 bảng/tenant), catalog sẽ là giới hạn đầu tiên khi số tenant lên hàng nghìn. ACC lại đang tạo schema cho cả tenant không mua ACC.

Gợi ý *(đề xuất, chưa thảo luận với team)*:
1. Gom về **một hàm duy nhất** tính tên schema, dùng ở cả lúc tạo lẫn lúc đọc. Hoặc siết regex mã tenant thành `^[A-Za-z0-9_]+$`.
2. Phòng thủ nhiều lớp: dùng `SET LOCAL search_path` trong transaction của request thay vì ghép chuỗi; cân nhắc RLS cho các bảng `public` có `co_cd` / `co_id`.
3. Migration cho số tenant lớn: mỗi schema một transaction, ghi lại version theo schema.
4. Consumer: thêm DLT và job đối soát "tenant có module X nhưng thiếu schema X". ACC nên lọc `modules[]`.
5. Giữ đường lui **hybrid**: `TenantDataSourceManager` vẫn là điểm trừu tượng. Có thể map riêng khách hàng lớn sang DB/host riêng mà không đổi mô hình chung.

---

## 7. Chưa xác minh được

- UI wizard trong com-fe (validate phía client, cách gửi `accounting`).
- hr-x-core xử lý `tenant.module_granted` thế nào.
- sale-service và hrm-core dùng DB/schema nào.
- Thời gian thực tế của `CREATE TABLE … LIKE` với 24 và 595 bảng; số tenant hiện có trên từng môi trường.
- Lý do chính thức của việc chuyển mô hình: commit `5442c8a` và `854ff6e` không có message body.
