# ARCHITECTURE_ANALYSIS — CLT Office (ACC + nền tảng dùng chung)

> Nhãn: **[Đã xác minh]** (đã mở file, có đường dẫn) · **[Giả định]** · **[Chưa rõ]**.
> Đường dẫn tính từ `d:\HoangHao\CLV\CLT_Office` trừ khi ghi khác.

---

## 1. Kiến trúc tổng thể

Kiểu kiến trúc: **micro-frontend + backend-for-frontend + microservice gRPC, đa tenant theo schema**, trên một cụm PostgreSQL/Kafka dùng chung. [Đã xác minh]

```mermaid
flowchart LR
  B[Browser] --> NG[nginx :3000 / edge TLS]
  NG --> H[host-fe<br/>shell Module Federation]
  H -. remoteEntry.js .-> AFE[acc-fe<br/>remote 'acc']
  H -. remoteEntry.js .-> CFE[com-fe<br/>remote 'com']
  H -. remote khác .-> OTH[sale / hrm / asset / approval / purchasing / budget]

  AFE -->|REST /api| ABFF[acc-bff :9098]
  AFE -->|REST đăng nhập| CBFF[com-bff :9091]
  CFE -->|REST /api/com| CBFF

  ABFF -->|gRPC + JWT + x-service-token| ASVC[acc-service :45072]
  CBFF -->|gRPC| CSVC[com-service :50051]
  CBFF -->|gRPC| NSVC[ntfc-service :50068]
  CSVC -->|gRPC SendDirectEmail| NSVC
  ASVC -->|gRPC client| CSVC

  ASVC --> PG[(PostgreSQL<br/>acc_&lt;coCd&gt;)]
  CSVC --> PGC[(PostgreSQL<br/>public / saas_&lt;coCd&gt;)]
  NSVC --> PGN[(PostgreSQL<br/>ntfc + pgboss_ntfc)]

  CSVC -- outbox --> K[(Kafka)]
  K --> NSVC
  K -- tenant provisioning --> ASVC
  HRM[hrm-core] --> K
  K --> CSVC
  NSVC -. pg_notify ntfc_in_app .-> CBFF
  CBFF -. SSE .-> B
  CSVC -->|HTTP| FS[file-service → Garage S3]
```

Chú thích bằng chứng cho từng cạnh ở §3.

---

## 2. Thành phần và trách nhiệm

| Thành phần | Trách nhiệm | Bằng chứng chính |
|---|---|---|
| **host-fe** | Shell: layout, đăng nhập, refresh token, SideNav, hộp thư thông báo; nạp 8 remote bằng Module Federation; không chứa màn nghiệp vụ | `clt-common/host-fe/vite.config.ts`, `src/routes.tsx`, `docs/architecture-overview.md` |
| **acc-fe** | UI kế toán (123 thư mục feature, 118 page); chạy độc lập (cổng 3001) hoặc remote `acc` | `clt-accounting/acc-fe/vite.config.ts`, `src/remote/AccountingApp.tsx` |
| **acc-bff** | Cổng REST (prefix `/api`): verify JWT, đổi DTO REST → request gRPC, gắn metadata tenant/kỳ/ngôn ngữ, map lỗi gRPC → HTTP | `acc-bff/src/main.ts`, `src/auth/`, `src/infrastructure/grpc/` |
| **acc-service** | Toàn bộ nghiệp vụ kế toán: 125 thư mục domain, ~691 `@GrpcMethod`, SQL thô trên schema tenant, dựng bút toán, khóa sổ, đánh số chứng từ, provisioning tenant | `acc-service/src/domains/`, `src/infrastructure/` |
| **acc-proto** | Contract gRPC dùng chung: 241 `.proto`, 125 service, 689 RPC; sinh code bằng `buf` + `ts-proto`; publish bằng changeset | `acc-proto/src/app/acc/`, `acc-proto/CLAUDE.md` |
| **com-bff / com-service / com-proto** | Nền tảng dùng chung: đăng nhập và cấp JWT RS256, user/role/menu/button, company & tenant, mã chung, đa ngôn ngữ, audit log, proxy thông báo, tỷ giá Vietcombank | `clt-com/com-service/src/module/`, `com-bff/src/presentations/` |
| **ntfc-service / ntfc-proto** | Nền tảng thông báo: Kafka consumer → fan-out → email / web push / in-app; template, preference, retry, delivery monitor | `clt-ntfc/ntfc-service/README.md`, `src/workers/` |
| **clt-common-fe** | Thư viện UI/design system `@clt-office/common-fe` (grid, form, modal, import Excel, shell, theme) | `clt-common/clt-common-fe/README.md` |
| **clt-deployment** | docker-compose + `shared.json` + nginx + garage + CI template cho dev/test/uat/prod | `clt-deployment/README.md`, `compose/`, `nginx/` |

---

## 3. Giao tiếp giữa các thành phần

| Từ → Đến | Giao thức | Chi tiết | Bằng chứng |
|---|---|---|---|
| Browser → host-fe → remote | HTTP + `remoteEntry.js` | `shareStrategy: 'loaded-first'`, singleton react/antd/react-query/i18next | `host-fe/vite.config.ts`, `acc-fe/vite.config.ts` |
| acc-fe → acc-bff | REST JSON | URL `VITE_BFF_URL`; chọn http/https theo scheme trang | `acc-fe/src/services/api/gateway.ts` |
| acc-fe → com-bff | REST | `VITE_AUTH_BFF_URL` (đăng nhập, refresh) → com-bff là **BFF đăng nhập dùng chung** | `acc-fe/config/dev.json`, `gateway.ts` |
| acc-bff → acc-service | gRPC | Mỗi domain có `*.grpc.setup.ts` (client) + `*.usecase.ts`; metadata gắn tự động bằng Proxy; deadline 5 phút | `acc-bff/src/domains/*/`, `auto-metadata-grpc-client.factory.ts` |
| acc-service → com-service | gRPC | `com-client/*` (admin-user, administrative, audit-log, common-code, employee, organization) | `acc-service/src/infrastructure/grpc/com-client/` |
| com-bff → com-service | gRPC | client `'FactoryPackage'`, `COM_GRPC_ENDPOINT` | `com-bff/src/app.module.ts` |
| com-bff → ntfc-service | gRPC | client `'NtfcPackage'` | `com-bff/src/app.module.ts` |
| com-service → ntfc-service | gRPC | `SendDirectEmail` cho email bảo mật đăng nhập | `com-service/src/module/auths/` |
| com-service → Kafka → ntfc-service | Kafka | outbox `{schema}.com_evnt_otbx`, cron 10 giây, topic `<prefix>.com.user` | `com-service/docs/com-event-outbox.md` |
| Kafka → acc-service | Kafka | sự kiện tạo tenant → `AccTenantProvisionService` (idempotent qua `public.consumed_events`) | `acc-service/src/infrastructure/kafka/` |
| ntfc-service → com-bff → browser | `pg_notify('ntfc_in_app')` → `LISTEN` → SSE | com-bff phải nối cùng DB với ntfc-service | `com-bff/docs/realtime-in-app-notifications.md` |
| com-service → file-service | HTTP REST | `FILE_SERVICE_URL`, `FILE_SERVICE_API_KEY` | `com-service/src/module/files/` |

Điểm lưu ý:
- **Không có service-discovery động**: địa chỉ gRPC là biến cấu hình (`ACC_SERVICE_GRPC_ENDPOINT`, `COM_GRPC_ENDPOINT`, `NTFC_SERVICE_GRPC_ENDPOINT`) từ `shared.json` hoặc `config/<env>.json`.
- Thứ tự deploy "callee trước caller" được ghi ở `clt-deployment/README.md`; compose không có `depends_on` giữa các service (chỉ `hrm-core→hrm-redis`, `kafka-ui→kafka`).
- `ntfc-bff` và `ntfc-fe` **không còn** trong workspace; `ntfc-service/ONBOARDING.md` vẫn nhắc `ntfc-bff:9098` (cổng này nay là acc-bff) → tài liệu cũ. [Đã xác minh]

---

## 4. Mẫu kiến trúc và mẫu thiết kế (có bằng chứng)

| Mẫu | Nơi áp dụng | Bằng chứng |
|---|---|---|
| **BFF** | acc-bff, com-bff tách khỏi service; BFF không chứa nghiệp vụ, chỉ DTO + chuyển tiếp | `acc-bff/src/presentations/` vs `src/domains/` |
| **Contract-first (proto)** | mọi RPC phải khai trong `acc-proto` trước; quy ước: list có `PageRequest`, tiền/số lượng là `string`, ngày là `yyyyMMdd`, không đổi/xóa field đã publish | `acc-proto/CLAUDE.md`, `src/buf.yaml` (breaking `FILE` + `WIRE_JSON`) |
| **Schema-per-tenant** | mỗi công ty một schema `acc_<coCd>`, cùng database | `acc-service/src/utils/schema.util.ts`, `tenant-datasource.manager.ts` |
| **Template-schema cloning** | schema mẫu `saas_template_acc` (595 bảng) được nhân bản bằng `CREATE TABLE … (LIKE template INCLUDING ALL)` | `acc-service/scripts/saas_template_acc.sql`, `acc-tenant-provision.service.ts` |
| **Unit-of-work theo request** | `UserContextInterceptor` mở transaction cho **mỗi RPC**, đặt `manager` vào `AsyncLocalStorage`; commit rồi chạy các callback `afterCommit` | `acc-service/src/infrastructure/interceptors/user-context.interceptor.ts` |
| **Transactional outbox** | com-service ghi sự kiện cùng transaction rồi relay lên Kafka | `com-service/docs/com-event-outbox.md` |
| **Idempotent consumer** | `public.consumed_events` | `acc-service/scripts/create-consumed-events.sql`, migration `1753600000000-ConsumedEvents.ts` |
| **Proxy/Decorator cho gRPC client** | `createAutoMetadataGrpcClient` bọc mọi call để tự gắn metadata | `acc-bff/src/infrastructure/grpc/auto-metadata-grpc-client.factory.ts` |
| **Use-case class** | mỗi domain BFF có `<x>.usecase.ts` kế thừa `BaseGrpcUsecase` | `acc-bff/src/domains/` |
| **Guard + Interceptor + Pipe toàn cục** | `GrpcJwtGuard`, `UserContextInterceptor`, `ValidationPipe(whitelist, transform)`; ở BFF `RestAuthGuard`, `RestContextInterceptor`, `GrpcExceptionFilter` | `acc-service/src/main.ts`, `acc-bff/src/main.ts` |
| **LRU cache DataSource theo tenant** | tối đa 30 DataSource, TTL idle 10 phút, pool 3/tenant, `search_path=<schema>` | `tenant-datasource.manager.ts` |
| **Strategy** (legacy) | tích hợp hóa đơn điện tử theo nhà cung cấp | `infoplus_accounting/diagrams.md` (chỉ legacy) |
| **Shared library cho nghiệp vụ phiếu** | `slip-common` (80 file): đánh số, khóa sổ, dựng bút toán, tính thuế, preview xóa… | `acc-service/src/domains/slip-common/` |
| **Compound component + feature folder** | acc-fe: mỗi feature gồm `index.tsx`, `components/`, `hooks/`, `helpers/` | `acc-fe/docs/feature-folder-structure.md` |
| **Keep-alive tabs** | `tabStore` + `KeepAliveOutlet` + `TabSync` | `acc-fe/src/stores/tabStore.ts`, `components/shell/` |

### Quyết định kỹ thuật có chứng cứ
1. **Bỏ BSR remote của `buf`**, chạy `ts-proto` local, vì plugin remote bị rate-limit làm release fail ngày 2026-08-25 (comment trong `acc-proto/src/buf.gen.yaml`).
2. **Chỉ cho bump `patch`** với `acc-proto`; `mr-check` fail nếu changeset là `minor/major` (`acc-proto/CLAUDE.md`).
3. **Bỏ cookie, chỉ dùng Bearer** ở acc-bff/com-bff (`auth.guard` đọc header Authorization; comment "cookies were removed").
4. **Gỡ GraphQL/Apollo** khỏi acc-fe (PORTING.md ghi đã gỡ) và dùng REST + React Query.
5. **Chuyển admin/master-data sang com-fe**: `AccountingApp.tsx` có component `MovedToCom` chuyển hướng sang `/com/*`.
6. **ntfc đổi từ schema-per-tenant sang một schema chung có cột `co_cd`** (`clt-ntfc/ntfc-service/docs/single-schema-migration-plan.md`; code `run-in-tenant-transaction.ts` dùng DataSource chung). `docs/contracts/kafka-domain-event.md` vẫn ghi `ntfc_<coCd>` → tài liệu cũ.
7. **pm2 chạy trực tiếp `nest start` thay vì `yarn`** để tránh lỗi `spawn EINVAL` trên Windows (CVE-2024-27980) — comment trong `ecosystem.config.js`.
8. **Giữ nguyên tên bảng/cột legacy** `AC_*_T`, cột UPPER_CASE, khóa `MEMB_BUSNPERS_NO` + `CORP_CODE` + `MEMB_SLIP_NO` để parity với stored procedure (`acc-service/scripts/saas_template_acc.sql`, `legacy-tenant.util.ts`).

---

## 5. Cơ sở dữ liệu và đa tenant

### 5.1 Mô hình tenant
- **acc-service**: `getSchemaByUsrCoCd(coCd)` → `acc_<coCd>` (chữ thường, regex `^[a-z0-9_]+$`). Mỗi DataSource gắn `extra.options = '-c search_path=<schema>'`, `synchronize:false`, `SnakeNamingStrategy`. [Đã xác minh `acc-service/src/infrastructure/tenant/tenant-datasource.manager.ts`]
- **com-service**: CLV/CLT ánh xạ vào `public`, tenant khác vào `saas_<co_cd>`; `TenantSchemaInterceptor` đọc claim `usrCoCd` (hoặc metadata `usrcocd`, hoặc suy từ domain email qua `public.com_co.co_dmn`); token đã verify luôn thắng header. [Đã xác minh theo báo cáo, mở `com-service/src/module/shared/helper.ts`]
- **ntfc-service**: một schema chung (`DB_SCHEMA` mặc định `ntfc`) + cột `co_cd`; hàng đợi pg-boss ở schema `pgboss_ntfc`.
- **Tenant đặc biệt**: `legacy-tenant.util.ts` hard-code `clt → 8888888888`, `clv → 8045661300`; tenant khác dùng chính `coCd` làm `MEMB_BUSNPERS_NO`. [Đã xác minh qua báo cáo; `ACC_COMPANIES` đã `@deprecated`, còn rỗng]

### 5.2 Provisioning tenant
1. com-service phát sự kiện (outbox → Kafka).
2. `KafkaDynamicConsumerService` (chỉ bật khi `ACC_TENANT_CONSUMER_ENABLED=true`) nhận sự kiện.
3. `AccTenantProvisionService.provision()`: Phase 1 `createTenantSchema` (transaction, kiểm `public.consumed_events`, `CREATE SCHEMA`, nhân bản từng bảng từ `saas_template_acc`); Phase 2 `seedDefaultDataSet` (dữ liệu mặc định, cấu hình kế toán theo `company-defaults.util.ts`).
4. Template có **partition seed**: dòng `MEMB_BUSNPERS_NO='0000000000'`, `CORP_CODE='0000'` (`src/constants/seed.constants.ts`).

### 5.3 Quy ước schema (từ DDL đã đọc)
- Bảng `AC_<MODULE>_<ENTITY>_[H|D]_T` (`_H_T` header, `_D_T` detail); bảng hệ thống `SY_*`. 127 hằng tên bảng trong `acc-service/src/constants/tables.constants.ts`.
- Khóa nghiệp vụ: `MEMB_BUSNPERS_NO` (tenant) + `CORP_CODE` (công ty/chi nhánh) + `MEMB_SLIP_NO` (số phiếu nội bộ).
- Cột audit `INSERT_ID/IP/DT`, `MODIFY_ID/IP/DT`; tên đa ngữ `_VIE/_KOR/_ENG/_JPN`.
- **Không có FK cứng** trong DDL mẫu `ddl_table_bank_expense.txt`; toàn vẹn dữ liệu do logic ứng dụng (ở legacy là stored procedure) đảm bảo. [Đã xác minh trên file 330 dòng, 10 bảng; chưa quét toàn bộ 595 bảng]
- Nhiều cột ngày lưu dạng chuỗi `YYYYMMDD`; số tiền kiểu numeric/`string` ở proto, tính bằng `decimal.js`.

### 5.4 Bảng trọng yếu
| Bảng | Vai trò | Chứng cứ |
|---|---|---|
| `AC_GNR_SLIP_T` | Sổ bút toán — mọi module ghi Nợ/Có vào đây; `DEB_CRD='3'` Nợ, `'4'` Có | `slip-common/journal-lines.ts` |
| `AC_CSBK_H_T` | Header chứng từ thu/chi tiền mặt-ngân hàng | `ddl_table_bank_expense.txt`, `infoplus_accounting/diagrams.md` |
| `AC_REL_SLIP_T` | Liên kết chứng từ ↔ chứng từ | cùng file |
| `AC_SLIP_SEQ_T` | Bộ đếm số phiếu theo chi nhánh/ngày/loại; được dùng trong bank-payment, bank-receipt, cash-payment, bank-customer-receipt… | `grep` trong `acc-service/src/domains/` |
| `AC_SYS_AUTOID` | Bộ đếm **số chứng từ** theo (tenant, VOUCHER_CATEGORY), khóa `FOR UPDATE`; tối đa 20 ký tự (50 cho loại 104, 109) | `slip-common/voucher-number.ts` |
| `AC_PRDNO_T` | Kỳ kế toán/năm tài chính | `book-lock.ts`, `tenant-datasource.manager.ts#hasFiscalYear` |
| `AC_BOOK_LOCKED_H_T` / `_D_T` (+ bảng log) | Khóa sổ | `book-lock.repository.ts`, migration `BookLockLog` |
| `AC_ACC_SBJ_T` | Hệ thống tài khoản | báo cáo legacy `mydocs/Database.md` |
| `AC_ORGZT_T` | Tổ chức/bộ phận | `tool-transfer.service.ts` |
| `AC_TOOL_SLIP_H_T`, `AC_TOOL_DEP_USE_T` | Chứng từ CCDC; phân bổ bộ phận sử dụng | `tool-transfer.service.ts` |
| `public.consumed_events` | Idempotency Kafka | migration `ConsumedEvents` |
| `AC_TERM_DEPOSIT_T` | Sổ tiền gửi có kỳ hạn (**2 dạng schema** trên dev) | memory dự án, chưa có trong migration |

### 5.5 Truy cập dữ liệu
- TypeORM chủ yếu để **quản lý kết nối + entity + migration**; truy vấn nghiệp vụ là SQL thô tham số hóa (192 file có `.query(`, 23 file dùng repository/QueryBuilder).
- Repository có file `sql/*.sql` đi kèm (một số repo trong `infrastructure/postgresql/repositories/`).
- Giao dịch lấy từ `UserContextStorage` (AsyncLocalStorage), không truyền `manager` qua tham số.

---

## 6. Xác thực, phân quyền và an ninh

Luồng: Browser đăng nhập qua com-bff → com-service ký JWT RS256 (`type: 'access'`, claim `usrCoCd`, `usrId`…) → FE gửi `Authorization: Bearer` tới acc-bff → acc-bff verify bằng `JWT_PUBLIC_KEY` → forward **nguyên bearer** + `x-service-token` qua gRPC → acc-service verify lại → lấy tenant từ claim. [Đã xác minh: `acc-bff/src/auth/`, `acc-service/.../grpc-jwt.guard.ts`]

Đặc điểm:
- Token sai bị từ chối **kể cả khi có** `x-service-token` (tránh dùng token hỏng để leo quyền).
- `@Public()` cho route công khai (acc-bff `public.guard.ts`, acc-service `public.decorator.ts`).
- **Không có kiểm tra menu/role ở acc-bff**; acc-fe dùng `RequireAuth`, `RequireModuleGroup`, `RequireMenuAccess` (`components/layout/`). → Quyền ACC chủ yếu phía client. [Cần xác nhận có rào chắn khác ở tầng service hay không.]
- Xác thực bổ sung ở com-service: blacklist token (`token-store.service.ts`), device trust + OTP, link đặt lại mật khẩu.
- Rủi ro đã ghi nhận: khóa `TAX_LOOKUP_API_TOKEN` commit trong `acc-bff/config/dev.json`; `clt-deployment` chứa secret plaintext.

---

## 7. Cấu trúc mã nguồn và điểm vào

### 7.1 acc-service (`clt-accounting/acc-service/src/`)
```
main.ts                  điểm vào: createMicroservice(gRPC) + guard/pipe/interceptor toàn cục
app.module.ts            import ~125 module domain
config/load.ts           merge common.json + env.json vào process.env (import đầu tiên); giải mã DB_PASSWORD
helpers/setup.ts         khai báo thủ công ~125 package + protoPath cho gRPC
domains/<x>/             <x>.module.ts, <x>.controller.ts (@GrpcMethod), <x>.service.ts, *-validator.ts, *.spec.ts
domains/slip-common/     thư viện nghiệp vụ phiếu dùng chung (80 file)
infrastructure/
  tenant/                TenantDataSourceManager, tenant.context
  kafka/                 consumer động + provisioning tenant
  grpc/com-client/       client sang COM
  guards/ interceptors/  GrpcJwtGuard, UserContextInterceptor
  postgresql/            entities (108), repositories, migrations (20), triggers, datasource
constants/               tables.constants.ts, seed.constants.ts
utils/                   schema.util.ts, reject-error.ts, user-context.ts, legacy-tenant.util.ts
translation/             en.ts, vi.ts, ko.ts (thông điệp lỗi)
```

### 7.2 acc-bff (`clt-accounting/acc-bff/src/`)
```
main.ts                  prefix /api, ValidationPipe, RestContextInterceptor, GrpcExceptionFilter, Swagger /api/docs
auth/                    RestAuthGuard (APP_GUARD), JwtAuthService, @Public
presentations/<x>/       controller + module + dto/   (122 controller)
domains/<x>/             <x>.grpc.setup.ts + <x>.usecase.ts + usecase.module.ts
infrastructure/grpc/     auto-metadata-grpc-client.factory.ts
common/                  paging.dto, toPageRequest, …
```

### 7.3 acc-fe (`clt-accounting/acc-fe/src/`)
```
main.tsx → bootstrap.tsx → App.tsx   (async bootstrap cho federation; setupCommonFe())
remote/                  AccountingApp.tsx, PublicUserGuide.tsx, RemoteSessionBridge.tsx
routes/                  index.tsx (createBrowserRouter, lazy), accounting/index.tsx, hrm/index.tsx
pages/accounting/        118 page mỏng
features/accounting/     123 thư mục (màn nghiệp vụ + shared + slip-common)
services/api/            140 fetcher;  services/hooks/  130 hook react-query;  gateway.ts chọn host
stores/                  zustand
lib/http.ts              axios wrapper + refresh token
components/{common,layout,shell,design-system,pdf}
i18n/locales/            en.ts, ko.ts, vi.ts
```

### 7.4 acc-proto
`src/app/acc/<snake_domain>/{base,service}/v1/<snake_domain>.proto` (model ở `base`, request/response + `service` ở `service`); `common/v1/common.proto` có `Success`, `Pagination`, `PageRequest`, `PageInfo`. Ngoại lệ không có `base/`: `acc_common`, `bank`, `common_code`, `employee`.

---

## 8. Luồng thực thi tiêu biểu

### 8.1 Khởi động và đăng nhập
1. `host-fe` tải → `RequireAuth` → trang đăng nhập (shell) gọi com-bff `auths` → com-service ký JWT.
2. Shell mount remote `acc` (`AccountingApp`) hoặc `com`; `RemoteSessionBridge` chuyển phiên cho remote.
3. FE chọn công ty / năm tài chính → `companyStore`, `fiscalYearStore` → header `x-corp-code`, `x-prdno` trên mọi call.

### 8.2 Một lời gọi nghiệp vụ (ví dụ danh sách)
`FE page → services/hooks (react-query) → services/api (axios) → acc-bff controller → usecase (gRPC client + metadata tự gắn) → acc-service controller (@GrpcMethod) → GrpcJwtGuard → UserContextInterceptor (BEGIN, ALS) → service → repository (SQL thô trên search_path=acc_<coCd>) → COMMIT/ROLLBACK → afterCommit`.

### 8.3 Vòng đời một chứng từ (`sales-slip`, các loại phiếu khác theo cùng khuôn [Giả định])
- **List**: `GET /api/accounting/sales-slips` → `GetListSalesSlip(SearchSlipRequest)`.
- **Preview số phiếu**: `NextVoucherNo` → `previewVoucherNo` (không tăng bộ đếm).
- **Save** (`sales-slip.service.ts#saveSalesSlip`): validate (header, `BIZ_CD`, `CUST_CD`, ≥1 dòng) → `assertDates`/`assertNotLocked`/`assertInOpenPeriod` → phiếu mới: `nextSlipNo` + `buildMembSlipNo` → `buildSalesJournal` → `journalRepo.replaceForSlip` (xóa rồi ghi lại các dòng `AC_GNR_SLIP_T`, kèm `debtOffsetRows`, `bandRows`).
- **Delete**: không `force` → trả preview (`deletedSlipNos`, `blockedSlipNos`, `blocked`, `warnings`); có `force` → `deleteSlips` + `applyDaySumDecrement`.
- **In PDF**: `POST sales-slips/payment-request/pdf`; service `report-pdf` dùng `pdfkit`.

### 8.4 Trace đã đối chiếu 4 repo: Điều chuyển CCDC (`tool-transfer`)

| Tầng | File / vị trí | Nội dung đã xác minh |
|---|---|---|
| Proto | `acc-proto/src/app/acc/tool_transfer/{base,service}/v1/tool_transfer.proto` | 13 RPC: `SearchToolTransfer`, `GetToolTransfer`, `GetToolStock`, `GetToolAllocationDefault`, `SaveToolTransfer`, `DeleteToolTransfer`, `CheckToolTransferHasDataAfter`, `PreviewToolTransferNextVoucher`, `SearchToolTransferTools`, `ListToolTransferHolderDepts`, `GetAdjacentToolTransfer`, `ListToolTransferSlips`, `DeleteToolTransfers` (dùng `slip_common.DeleteSlipsRequest`) |
| Service | `acc-service/src/domains/tool-transfer/tool-transfer.controller.ts` | 13 `@GrpcMethod('ToolTransferService', …)` khớp 1-1 với proto |
| Service | `tool-transfer.service.ts`, `tool-transfer-validator.ts`, `tool-transfer-calc.ts` | nghiệp vụ, validate, tính toán; test: 10+ file `tool-transfer.*.spec.ts` (save, edit, delete, delete-many, lookup, allocation, adjacent, has-data-after, list-slips, search) |
| BFF | `acc-bff/src/presentations/tool-transfer/tool-transfer.controller.ts` | `@Controller('accounting/tool-transfer')` với 15 route: `GET /`, `GET slips`, `POST delete`, `GET stock`, `GET distribution-default`, `GET preview-voucher`, `GET tools`, `GET holder-depts`, `POST has-data-after`, `POST /`, `GET :membSlipNo`, `GET :membSlipNo/adjacent`, `GET :membSlipNo/has-data-after`, `DELETE :membSlipNo`, `PUT :membSlipNo` |
| BFF | `acc-bff/src/domains/tool-transfer/tool-transfer.{grpc.setup,usecase,usecase.module}.ts` | client gRPC + use-case |
| FE | `acc-fe/src/routes/accounting/index.tsx:331-332` | route `tool-transfer`, `tool-transfer-list` (lazy page) |
| FE | `acc-fe/src/features/accounting/tool-transfer/components/{editor,list}/…` | `ToolTransferWorkspace`, `ToolTransferHeaderForm`, `TransferLinesTab`, `DistributionTab`, pickers (`ToolPickerModal`, `HolderDeptPickerModal`), `ToolTransferListView`, `ToolTransferSearchSection`; helpers `allocationForm.ts`, `constants.ts` |
| DB | `AC_TOOL_SLIP_H_T`, `AC_TOOL_DEP_USE_T`, `AC_ORGZT_T` | xuất hiện trong `tool-transfer.service.ts` (chưa quét đủ các bảng khác của repository) |

Đây là mẫu tiêu biểu cho "một màn nghiệp vụ = 1 domain proto + 1 domain service + 1 cặp domain/presentation BFF + 1 feature FE + 1–2 page".

### 8.5 Khóa sổ và kỳ kế toán
`book-lock-rule.ts`: phiếu bị chặn nếu khóa đang bật và `slipDt <= ngày khóa` (theo company hoặc chi nhánh `BIZ_CD`); `assertNotLocked` (`BOOK_LOCKED`, MSG_6587), `assertInOpenPeriod` (`FISCAL_YEAR_NOT_FOUND`, `SLIP_DT_OUT_OF_PERIOD`) có mặt ở 27 file domain; `fx-period-guard.ts` chặn sửa phiếu ngoại tệ khi đã có phiếu đánh giá lại.

### 8.6 Xử lý lỗi
`createReject(moduleName)` (`acc-service/src/utils/reject-error.ts`) ném `RpcException({code, message: JSON{type, details, domain:'ACC', dataError}})`; thông điệp tra theo ngôn ngữ (`en`/`vi`/`ko`) từ `src/translation/`. `GrpcExceptionFilter` của BFF map gRPC → HTTP (`FAILED_PRECONDITION`, `INVALID_ARGUMENT` → 400; `UNAUTHENTICATED` → 401; `DEADLINE_EXCEEDED` → 504).

---

## 9. Điểm yếu kiến trúc và nợ kỹ thuật (đã xác minh)

| Mức | Vấn đề | Chứng cứ |
|---|---|---|
| Cao | Quyền menu/role chỉ chặn ở FE cho ACC | `AccountingApp.tsx` comment, không có guard ở acc-bff |
| Cao | Secret nằm trong repo (`TAX_LOOKUP_API_TOKEN`, `clt-deployment`) | `acc-bff/config/dev.json`, `clt-deployment/README.md` |
| Trung bình | Phát hành proto dễ "im lặng thất bại" nếu quên changeset | `acc-proto/CLAUDE.md` |
| Trung bình | Danh sách 125 package proto khai tay + mỗi domain BFF một `grpc.setup.ts` → nhiều bước lặp khi thêm domain | `acc-service/src/helpers/setup.ts`, `acc-bff/src/domains/*/` |
| Trung bình | Mỗi RPC là một transaction, kể cả RPC chỉ đọc nặng (báo cáo) → giữ kết nối pool (max 3/tenant) lâu | `user-context.interceptor.ts`, `tenant-datasource.manager.ts` [Giả định về tác động hiệu năng, chưa đo] |
| Trung bình | `AC_TERM_DEPOSIT_T` hai dạng giữa các tenant; seed 80410/80420 không có trong repo | memory dự án 2026-11-10/11 |
| Thấp | Tài liệu cũ: README acc-service/acc-fe, `PORTING.md`, `ntfc-service/ONBOARDING.md`, `README` clt-deployment (số service/key) | các file nêu |
| Thấp | Version lệch giữa checkout và consumer (acc-proto, ntfc-proto, common-fe) | `package.json` các repo |
| Thấp | Test FE chạy môi trường node, host-fe không có test | `vitest.config.ts` |
| Thấp | 9 TODO/FIXME ở acc-service (vd `fx-revaluation.service.ts:1181`, `purchase-slip.service.ts:1921`), 21 ở acc-fe, 0 ở acc-bff | báo cáo khảo sát (chưa đếm lại) |
| Thấp | Tên không đồng nhất giữa tầng (BFF `other-slips` vs service `other-slip`; FE route `bank-deposit-ledger` vs thư mục `bank-deposit-ledger-list`) | báo cáo khảo sát [chưa kiểm tra route] |

---

## 10. Chưa rõ / cần xác nhận
- Cơ chế deploy thật của acc-service/acc-bff/acc-fe và `com-fe` (chưa thấy CI file/compose).
- Rào chắn quyền ở tầng service (ngoài FE) cho ACC.
- Cách `com-proto/tradepartner` và `masterdata` được phục vụ (không thấy trong `grpc-config.ts` đoạn đã đọc).
- Hiệu năng/độ trễ thực tế, kích thước dữ liệu tenant, số tenant đang chạy.
- Vai trò chính xác của domain `circular-80` (chỉ có module + repository, có TODO).
- Redis còn dùng hay đã gỡ (tài liệu mâu thuẫn với compose).
