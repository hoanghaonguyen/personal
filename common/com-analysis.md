# Phân tích module COM (`clt-com`)

> Phân tích ngày 19/10/2026 từ source `clt-com` (nhánh `develop`). Phần tích hợp với ACC, NTFC, HRM và deployment lấy từ việc dò grep các repo lân cận, chưa đọc kỹ từng file.
> Bản trực quan có sơ đồ: [com-overview.html](com-overview.html)

## 1. Tổng quan

COM (Common) là tầng nền tảng dùng chung của CLT_Office. Nó giữ danh tính người dùng, tenant (công ty), phân quyền và master data cho mọi module nghiệp vụ còn lại (Kế toán, HRM, Thông báo, Sales). COM không làm nghiệp vụ. Việc của nó là trả lời mấy câu hỏi mà module nào cũng cần: ai đang đăng nhập, thuộc công ty nào, được xem menu nào và bấm nút nào, công ty đó đã được cấp những module nào.

`clt-com` gồm 3 git repo con, cùng viết bằng NestJS + TypeScript:

| Repo | Vai trò | Cách chạy |
|---|---|---|
| `com-bff` | REST gateway cho frontend, prefix `/api/com`, cổng 9091 | HTTP, có Swagger |
| `com-service` | Microservice nghiệp vụ, không có HTTP | gRPC cổng 50051 + Postgres + Kafka |
| `com-proto` | Hợp đồng gRPC, publish thành package npm `@clv-factory-com/factory-com-protobuf` | `buf generate` + changesets |

**Vì sao có COM** (phần này là suy luận, kèm bằng chứng):
- `acc-spec-kit/.specify/memory/constitution.md` ghi: *"The COM public schema is the source of truth for tenant/company/module…"*.
- Tên package `@clv-factory-com`, câu *"COM (Factory) product line"* trong README của service và các template schema `mes/mrp/wms/lgs` cho thấy COM được lấy lại từ nền tảng CLV Factory rồi chỉnh cho SaaS CLT Office.
- Tên package nội bộ là `saas-com-acc-*`. Nhiều khả năng COM ra đời cùng lúc với module Kế toán (ACC).

## 2. COM phục vụ gì trong hệ thống

```
 host-fe / acc-fe (React, module federation)
        │  https://cltoffice.vn/com-bff/api/com/...
        ▼
   nginx ──► com-bff :9091 ──gRPC──► com-service :50051 ──► Postgres (public + saas_<co_cd>)
                │                         │
                ├─gRPC─► ntfc-service      └─ outbox ─(cron 10s)─► Kafka <prefix>.com.{user,tenant}
                ├─gRPC─► acc-service                                   │
                └─LISTEN pg 'ntfc_in_app' → SSE                        ├─► ntfc-service (đồng bộ profile, gửi mail reset password)
                                                                       └─► acc-service (tạo dữ liệu cho tenant mới)
 acc-service ──gRPC──► com-service (employee, auditlog, administrative, adminuser)
 acc-bff     ── tự verify JWT do COM ký (chỉ cần JWT_PUBLIC_KEY)
```

COM làm 6 việc chính:

1. **Cấp phát danh tính.** `AuthService` (`login`, `refreshToken`, `logout`, `verifyToken`, `forgotPassword`, `resetPassword`) ký JWT RS256. Chỉ com-service giữ private key, các module khác verify bằng public key.
2. **Quản lý tenant.** Tạo công ty, clone schema `saas_<co_cd>` từ `saas_template_com`, sau đó phát event `tenant.module_granted` để acc-service và HRM tạo dữ liệu riêng.
3. **Phân quyền RBAC theo menu và nút bấm.** Menus, buttons, menu-buttons, roles, access-roles, access-role-buttons. `PermissionService.checkUserPermission` là nơi mọi request admin đi qua.
4. **Master data dùng chung.** Master/sub codes, quốc gia, đơn vị hành chính, ngân hàng, bệnh viện, dân tộc, tôn giáo; tiền tệ và tỷ giá (đồng bộ từ Vietcombank); nhân viên, sơ đồ tổ chức, company code.
5. **Dịch vụ hạ tầng chung.** Đa ngôn ngữ, upload file, audit log (tự xóa lúc 3h sáng), bảng theo dõi saga, theo dõi lời gọi API.
6. **Gateway thông báo.** com-bff đứng trước ntfc-service với khoảng 15 nhóm route `notification-*`, và đẩy toast realtime qua SSE bằng Postgres `LISTEN ntfc_in_app`.

## 3. Bản đồ kiến trúc

### com-service (`src/module/*`)

| Nhóm | Module | Trách nhiệm | File chính |
|---|---|---|---|
| Danh tính | `auths` | Login, JWT, refresh, blacklist token, reset password | `auth.service.ts`, `token-store.service.ts` |
| Tenant | `companies`, `company-codes` | Tạo công ty và clone schema, profile, giới hạn tenant, event tenant | `company.service.ts` |
| Người dùng | `admin-users`, `employees`, `hrm-employee-sync` | Quản lý user, nhân viên, nhận event `hrm.employee` | `admin-user.service.ts`, `hrm-employee.consumer.ts` |
| Phân quyền | `menus`, `buttons`, `menu-buttons`, `roles`, `access-roles`, `access-role-buttons`, `access-menu` | RBAC và kiểm tra quyền | `access-role.service.ts`, `access-menu.service.ts` |
| Master data | `master-codes`, `administrative`, `countries`, `currencies` | Danh mục dùng chung, tỷ giá | `exchange-rate-sync.job.ts`, `vietcombank-rate.provider.ts` |
| Hạ tầng | `common-outbox`, `kafka`, `common-saga`, `common-api`, `audit-log`, `files`, `upload-file`, `language*`, `system-config` | Outbox → Kafka, saga, audit, file, i18n | `com-outbox.service.ts` |
| Dữ liệu | `entities/`, `database/` | 43 entity, migrations, seeders | `tenant-schema-datasource.manager.ts` |

### com-bff (`src/`)

| Nhóm | Vai trò | File chính |
|---|---|---|
| `presentations/*` (37 controller) | REST cho từng màn hình, chuyển sang com-service, ntfc-service hoặc acc-service; import/export Excel | `employees/`, `currencies/`, `administrative/` |
| `common/guards` | `AuthGuard`, `PermissionGuard` (global), `PlatformOperatorGuard`, `CrossTenantGuard` | `permission.guard.ts` |
| `common/config/permission-map.ts` | Ánh xạ tên handler sang luật menu và nút | `permission-map.ts` |
| `common/grpc` | Gắn `authorization`, `x-client-ip`, `accept-language` vào gRPC metadata | `grpc-metadata.factory.ts` |
| `docs/` | Swagger schema | `swagger.setup.ts` |

## 4. Điểm vào và luồng request

**Điểm vào:**
- `com-bff/src/main.ts`: HTTP, prefix `api/com`, tắt cache, CORS theo `CORS_ALLOWED_ORIGINS`.
- `com-service/src/main.ts`: `createMicroservice` gRPC, gắn `TenantSchemaInterceptor` global, bật `typeorm-transactional`.
- Cả hai chạy `config/load.ts` trước tiên: đọc `ENV_CONFIG_PATH` (JSON từ clt-deployment) và giải mã `DB_PASSWORD` dạng `enc:`.

**Luồng một request** (ví dụ `POST /api/com/roles`):
1. `RequestContextMiddleware` lưu token, IP, ngôn ngữ vào AsyncLocalStorage.
2. `AuthGuard` gọi gRPC `verifyToken` sang com-service.
3. `PermissionGuard`: `SUPER_ADMIN` cho qua; còn lại tra `PermissionMap` theo tên hàm handler, lấy `x-menu-url` và `x-button-code`, gọi `checkUserPermission`.
4. Controller → service → `GrpcMetadataFactory` → gRPC sang com-service.
5. `TenantSchemaInterceptor`: verify JWT, kiểm blacklist theo `jti`; lấy `co_cd` (metadata → token → domain email trong `public.com_co`); đổi ra schema qua `getSchemaByUsrCoCd` (`SUPER_ADMIN` → `public`, còn lại → `saas_<co_cd>`); lưu vào `UserContextStorage`.
6. Service query với tên schema ghi rõ, hoặc dùng DataSource riêng theo tenant (master-codes, administrative).
7. Nếu cần báo ra ngoài: ghi `com_evnt_otbx` trong cùng transaction; cron 10 giây đẩy lên Kafka.

**Multi-tenant:** một database dùng chung, mỗi tenant một schema (trước đây mỗi tenant một DB).

**Tạo tenant:** `AccessRoleService.provisionCompanyAccess` → `CompanyService.genDBForNewCompany` → `CREATE SCHEMA saas_xxx` → clone bảng từ `saas_template_com` → seed tiền tệ và danh mục hành chính → outbox `tenant.module_granted` → Kafka → acc-service. Nếu schema đã có thì chỉ phát lại event.

## 5. Phụ thuộc chính và lệnh

| Phụ thuộc | Vì sao quan trọng |
|---|---|
| `@clv-factory-com/factory-com-protobuf@0.14.4` | Hợp đồng BFF ↔ service, phải cùng version |
| `@clv-factory-acc/acc-proto`, `@clv-factory-ntfc/ntfc-proto` | com-bff gọi acc-service và ntfc-service |
| `typeorm` + `typeorm-transactional` + `typeorm-naming-strategies` | ORM, `@Transactional()`, snake_case |
| `@nestjs/jwt` (RS256), `bcrypt` | Ký/verify token, hash mật khẩu |
| `kafkajs` | Outbox → Kafka, nhận event HRM |
| `@nestjs/schedule` | 4 cron: outbox 10s, tỷ giá 1 phút, dọn token 1 giờ, dọn audit log 3h sáng |
| `exceljs`, `joi` (BFF) | Import/export Excel; kiểm env lúc khởi động |
| Registry npm GitLab | Cần `COM_PROTO_PAT_TOKEN` để `yarn install` |

```bash
yarn install                       # cần COM_PROTO_PAT_TOKEN
yarn start:local                   # đọc env/.env.local, chạy watch
yarn dev:shared                    # dùng DB dev chung của team, cẩn thận
yarn test | yarn test:cov | yarn lint | yarn typecheck
yarn migration:show                # chỉ đọc; migration:run và seed:* ghi DB, phải tự chạy tay
```

## 6. Rủi ro

**Đã kiểm trong code:**
1. Khóa AES viết cứng trong `src/config/load.ts` (cả BFF và service).
2. `bypass: true` trong `permission-map.ts` tắt phân quyền cho 5 màn hình admin (`com_btn`, `com_mnu_btn` còn trống).
3. PermissionMap tra theo tên hàm handler (key là tên field GraphQL cũ). Đổi tên hàm thì không tìm thấy luật và guard cho qua.
4. `session-identity.ts` trong com-bff chỉ có file test import, chưa nối vào `AuthGuard`. acc-bff có bản sao và có dùng.
5. Clone `com-proto` ở máy đang là `0.8.77`, thiếu proto currency, employee, file, auditlog… Code dùng `0.14.4`, acc-service dùng `0.12.9`.
6. README service còn mô tả mỗi tenant một DB. Comment `helper.ts` nói SEOYOUNG dùng `iz_main` nhưng code trả về `saas_sy`.
7. Tránh phụ thuộc vòng: acc-service gọi com-service, nên các kiểm tra cần ACC đặt ở com-bff (`AccCurrencyService`, khi lỗi coi là "đang dùng").
8. Service lớn: `admin-user.service.ts` 2237 dòng, `access-role.service.ts` 1252, `company.service.ts` 1223.
9. Interceptor chạy trên mọi lời gọi gRPC, có `console.log` mỗi lần.
10. Hai DataSource manager cùng tồn tại (`TenantDataSourceManager` passthrough, `TenantSchemaDataSourceManager` cache theo schema).

**Chưa kiểm (giả định):**
- sale-fe, hrm-fe có lẽ cũng gọi com-bff, nhưng không có trong workspace.
- Chưa thấy code acc-service gọi `CurrencyService.GetEffectiveRate`, mới có trong spec.
- hrm-core nhận `tenant.module_granted` theo comment trong code COM, chưa kiểm code HRM.

## 7. Lộ trình đọc 30 phút

| Thời gian | Bước | Đọc gì |
|---|---|---|
| 0–5' | Nắm hình dạng hệ thống | `com-service/README.md`, `com-service/docs/com-event-outbox.md` |
| 5–12' | Điểm vào và hợp đồng | `com-bff/src/app.module.ts`, `com-service/src/app.module.ts`, `com-service/src/config/grpc-config.ts` |
| 12–18' | Multi-tenant và ngữ cảnh | `tenant-schema.interceptor.ts` → `module/shared/helper.ts` → `utils/user-context.ts` |
| 18–24' | Auth và phân quyền | `auth.guard.ts`, `permission.guard.ts`, `permission-map.ts`, hàm `login` trong `auth.service.ts` |
| 24–30' | Đi trọn một feature | `currencies`: controller BFF → `grpc-currency.controller.ts` → `exchange-rate.service.ts` → `exchange-rate-sync.job.ts` |
