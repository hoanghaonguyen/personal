# TECH_STACK — CLT Office (phân hệ Kế toán và các dịch vụ dùng chung)

> Chỉ liệt kê công nghệ có bằng chứng trong source. Nhãn: **[Đã xác minh]** (đã mở file), **[Giả định]**, **[Chưa rõ]**.
> Phiên bản lấy từ `package.json` của từng repo (khoảng `^` nghĩa là bản tối thiểu, không phải bản đã cài). Package manager: **Yarn Classic 1.x** (`yarn.lock`) ở các repo NodeJS; riêng `com-proto` còn có `package-lock.json` [Đã xác minh: `clt-com/com-proto/package-lock.json` tồn tại].

---

## 1. Tổng quan theo lớp

| Lớp | Công nghệ | Nơi dùng | Trạng thái |
|---|---|---|---|
| Ngôn ngữ | TypeScript 5.7 (toàn bộ ACC/COM/NTFC) | tất cả | [Đã xác minh] |
| Frontend | React 19.2, Vite 6.1, Ant Design 6.5, Tailwind 4, React Router 7, TanStack Query 5, Zustand 5 | acc-fe, com-fe, host-fe | [Đã xác minh] |
| Micro-frontend | `@module-federation/vite` ^1.16 (host + remote) | host-fe, acc-fe, com-fe | [Đã xác minh] |
| BFF | NestJS 11 (Express), `@nestjs/swagger` 11 | acc-bff, com-bff | [Đã xác minh] |
| Backend | NestJS 11 microservice (gRPC), NestJS 10 (ntfc-service) | acc-service, com-service, ntfc-service | [Đã xác minh] |
| RPC | gRPC (`@grpc/grpc-js` ^1.14), Protocol Buffers, `buf`, `ts-proto` | giữa BFF ↔ service | [Đã xác minh] |
| CSDL | PostgreSQL (`pg` ^8.11) | acc-service, com-service, ntfc-service | [Đã xác minh] |
| ORM / truy cập dữ liệu | TypeORM ^0.3.20 (làm lớp kết nối + entity) nhưng nghiệp vụ chủ yếu **SQL thô** | acc-service, com-service, ntfc-service | [Đã xác minh] |
| Xác thực | JWT RS256 (do com-service cấp), `@nestjs/jwt` 11, `jsonwebtoken` 9 | tất cả BFF/service | [Đã xác minh] |
| Thông điệp | Apache Kafka (`kafkajs` ^2.2.4), outbox pattern | com-service, ntfc-service, acc-service | [Đã xác minh] |
| Hàng đợi | `pg-boss` ^12 (trên PostgreSQL) | ntfc-service | [Đã xác minh] |
| Cache | Redis (`ioredis` 5) — tùy chọn, tắt nếu không có `REDIS_HOST` | com-service | [Đã xác minh] |
| Lưu trữ file | Garage (S3-compatible) qua file-service | clt-deployment | [Đã xác minh về cấu hình; mã file-service ngoài workspace] |
| Test | Jest 30 + ts-jest (acc-service, acc-bff), Jest 29 (com, ntfc), Vitest 3.2 (FE), Storybook 10.6 | xem mục 8 | [Đã xác minh] |
| DevOps | GitLab CI, Docker, docker-compose, nginx, Harbor registry, pm2 (dev local) | clt-deployment, từng repo | [Đã xác minh] |
| Legacy | .NET Framework 4.8 WinForms, SQL Server, Infragistics 16.2, Stimulsoft | infoplus_accounting | [Đã xác minh] |

---

## 2. Frontend

### 2.1 acc-fe (`clt-accounting/acc-fe/package.json`)
- **Core**: `react ^19.2`, `react-dom ^19.2`, `vite ^6.1`, `typescript ^5.7`, `react-router-dom ^7.1`.
- **UI**: `antd ^6.5`, `@ant-design/icons ^6.3`, `tailwindcss ^4` (qua `@tailwindcss/vite`), `styled-components ^6.4`, `@phosphor-icons/react`, `sass-embedded`, `@fontsource-variable/noto-sans`.
- **Server state**: `@tanstack/react-query ^5.66`; **client state**: `zustand ^5` (stores: `companyStore`, `fiscalYearStore`, `moduleGroupStore`, `slipDateStore`, `tabStore`, `userProfileStore` trong `src/stores/`).
- **HTTP**: `axios ^1.18` bọc trong `src/lib/http.ts` (timeout 30s, refresh token, kiểm tra lệch danh tính session); `@microsoft/fetch-event-source` (SSE).
- **i18n**: `i18next ^26`, `react-i18next ^17`; 3 ngôn ngữ `en`, `ko`, `vi` tại `src/i18n/locales/` (tổng ~45k dòng).
- **Lưới / biểu mẫu**: `CustomTable`/`EditCustomTable` là shim re-export từ `@clt-office/common-fe` (`src/components/common/custom-table/CustomTable.ts`); form dùng Ant Design `Form`.
- **Khác**: `recharts ^3` (dashboard), `@dnd-kit/*`, `@xyflow/react` + `@dagrejs/dagre` (sơ đồ), `xlsx-js-style` (xuất Excel), `@tanstack/react-hotkeys 0.16.0`, `jwt-decode`, `js-cookie`, `dayjs`, `lodash`, `trumbowyg` + `react-trumbowyg` (soạn thảo), **`jquery ^4`** + `jquery-resizable-dom` (còn dùng).
- **Dep nội bộ**: `@clt-office/common-fe 3.4.0` (registry GitLab project 1344).
- **Scripts**: `dev` (vite mode dev, cổng 3001), `dev:mf`, `build` (`tsc -b && vite build`), `build:mf`, `lint`, `format`, `test` (`vitest run`).
- **Module Federation**: bật khi `VITE_ENABLE_MF=true`; remote tên `acc`, expose `./AccountingApp` và `./PublicUserGuide`; shared singleton: react, react-dom, react-router-dom, antd, react-query, i18next, react-i18next (zustand cố ý không share). `shareStrategy: 'loaded-first'` (`vite.config.ts`).

### 2.2 com-fe (`clt-com/com-fe/package.json`)
Cùng bộ React 19 / Vite 6 / antd 6.5 / TanStack Query 5 / Zustand 5 / i18next 26 / Tailwind 4; dùng `@clt-office/common-fe 3.5.0`. Chạy độc lập (cổng 3005) hoặc remote `com` expose `./ComApp`.

### 2.3 host-fe (`clt-common/host-fe/package.json`, `vite.config.ts`)
Shell Module Federation: `federation({name:'host', ...})` với **8 remote** (acc :3001, sale :3003, com :3005, hrm :3004, asset :3006, approval :3007, purchasing :3008, budget :3009). Shell sở hữu layout, đăng nhập, quên/đặt lại mật khẩu, Google OAuth, gia hạn token, `SideNav`/`AppHeader`, hộp thư thông báo. Phục vụ bằng nginx (`deployment/nginx.conf.template`).

### 2.4 clt-common-fe (`clt-common/clt-common-fe`)
- Thư viện UI `@clt-office/common-fe` (Vite library mode + `vite-plugin-dts`), Storybook 10.6 (72 file `*.stories.tsx`), Vitest 3 + happy-dom (53 file test).
- Có token thiết kế đồng bộ từ Figma (`yarn figma:sync`, `figma/snapshot.json`); phát hành lên registry GitLab bằng `yarn release <x.y.z>` (`scripts/release.mjs`).
- Lưu ý lệch version trong checkout: package.json local ghi 3.2.0, trong khi com-fe phụ thuộc 3.5.0 và acc-fe 3.4.0.

---

## 3. Backend

### 3.1 acc-service (`clt-accounting/acc-service/package.json`)
- **Framework**: NestJS `^11.0.1`, `@nestjs/microservices ^11.1.28` (transport gRPC), `@nestjs/config`, `@nestjs/jwt ^11`.
- **gRPC**: `@grpc/grpc-js ^1.14.4`, `@grpc/proto-loader`. Contract từ `@clv-factory-acc/acc-proto 0.7.211` và client COM từ `@clv-factory-com/factory-com-protobuf 0.15.0`.
- **CSDL**: `typeorm ^0.3.20`, `pg ^8.11.3`, `nestjs-typeorm-paginate`. Cấu hình `synchronize: false`, `SnakeNamingStrategy` (`src/infrastructure/postgresql/datasource/naming.strategy.ts`).
- **Tính toán / tiện ích**: `decimal.js` (tiền tệ), `lru-cache`, `lodash`, `class-validator`, `class-transformer`.
- **Kafka**: `kafkajs ^2.2.4` — chỉ dùng cho sự kiện cấp tenant (`src/infrastructure/kafka/`), bật bằng `ACC_TENANT_CONSUMER_ENABLED`.
- **PDF**: `pdfkit ^0.20` (domain `report-pdf`).
- **Test**: `jest ^30` + `ts-jest`; **Lint/format**: ESLint 9, Prettier 3; **Git hook**: husky 9.
- **Entry**: `src/main.ts` — `NestFactory.createMicroservice(AppModule, getGRPC())`; `GRPC_URL` mặc định `0.0.0.0:50072` (code), cổng thực tế dev trong compose là `45072`.
- **Script đáng chú ý**: `dev`, `migration:run|revert|run:prod` (TypeORM CLI), `seed:fx-cash-bank-tt99`, `seed:fiscal-year-acct-type`.

### 3.2 acc-bff (`clt-accounting/acc-bff/package.json`)
- NestJS 11 + Express (`@nestjs/platform-express`), `@nestjs/swagger ^11.4.5` (UI `/api/docs`), `axios`, `jsonwebtoken ^9`, `class-validator`.
- **Chỉ REST**, không có GraphQL (không có dependency `graphql`/apollo) [Đã xác minh: `package.json`].
- Prefix `/api`, cổng mặc định 9098, body limit 50 MB, CORS theo `CORS_ALLOWED_ORIGINS` (`src/main.ts`).

### 3.3 com-service / com-bff
- com-service (`saas-com-acc-backend-service`): NestJS 11 gRPC, TypeORM 0.3, `pg`, `kafkajs`, `ioredis 5`, `@nestjs/schedule`, `typeorm-transactional`, `bcrypt`, Jest 29. Cổng gRPC mặc định 50051.
- com-bff (`saas-com-acc-bff`): NestJS 11 REST, `@nestjs/swagger`, `exceljs`, `joi`. Prefix `api/com`, cổng 9091, Swagger tại `/api/docs`, xuất `openapi.json` mỗi lần khởi động.

### 3.4 ntfc-service (`clt-ntfc/ntfc-service/package.json`)
NestJS 10, TypeORM 0.3, `kafkajs`, `pg-boss ^12`, `nodemailer ^9`, `web-push`, `handlebars`, Jest 29. Một tiến trình duy nhất chạy gRPC API + Kafka consumer + worker pg-boss; cổng gRPC 50068.

---

## 4. Contract / Proto

| Gói | Công cụ | Ghi chú | Bằng chứng |
|---|---|---|---|
| `@clv-factory-acc/acc-proto` (0.7.205 local) | `buf ^1.32.1` + `ts-proto 1.163.0` (chạy local, không dùng BSR) | `nestJs=true`, `addGrpcMetadata=true`, `useDate=true`; lý do bỏ BSR ghi trong `src/buf.gen.yaml`: rate limit làm release fail ngày 2026-08-25 | `acc-proto/src/buf.gen.yaml` |
| `@clv-factory-com/factory-com-protobuf` (0.18.0) | `buf` + `stephenh-ts-proto`; có thêm template Java | CI `maven-publish` phát hành artifact Java (chỉ khi commit message `^Version Packages`) | `com-proto/buf.gen*.yaml`, `.gitlab-ci.yml` |
| `@clv-factory-ntfc/ntfc-proto` (1.0.2) | `buf` + `stephenh-ts-proto` | com-service pin 1.0.3, com-bff pin 1.0.5 → lệch với checkout | `ntfc-proto/package.json` |

Quản lý phát hành: `@changesets/cli` + `changesets-gitlab`, registry GitLab npm (acc-proto project 1330, com-proto 1349, ntfc-proto 1340, common-fe 1344).

---

## 5. Cơ sở dữ liệu và truy cập dữ liệu

- **PostgreSQL**, một database dùng chung (`DB_NAME=INFOERP` ở dev), **mỗi tenant một schema** (xem `ARCHITECTURE_ANALYSIS.md` §5).
- **ORM**: TypeORM giữ vai trò quản lý kết nối (`DataSource`), entity (108 file ở `acc-service/src/infrastructure/postgresql/entities/`) và migration. Nghiệp vụ viết bằng SQL thô: **192** file trong `acc-service/src` gọi `.query(`, chỉ **23** file dùng `getRepository`/`manager.find`/`createQueryBuilder` (đếm bằng `rg` của agent khảo sát; chưa đối chiếu lại).
- **Migration**: 20 file trong `acc-service/src/infrastructure/postgresql/migrations/` (timestamp dạng `1753600000000-ConsumedEvents.ts` … `1792100000000-TaxPayrollTarget.ts`).
- **Script SQL gốc**: `acc-service/scripts/saas_template_acc.sql` (595 `CREATE TABLE`), `saas_template_acc_data.sql`, `saas_template_acc_financial_xml_seed.sql`, `create-consumed-events.sql` … Thứ tự chạy bắt buộc: cấu trúc → dữ liệu → `consumed_events` (`acc-service/DEPLOYMENT.md`).
- **Trigger**: `acc-service/src/infrastructure/postgresql/triggers/ac-exch-mngsum.trigger.ts` (bảng tổng hợp tỷ giá).
- **Giao dịch**: mỗi RPC chạy trong một transaction, lưu `manager` vào `AsyncLocalStorage` (`UserContextInterceptor`).

---

## 6. Xác thực, phân quyền

| Thành phần | Cơ chế | Bằng chứng |
|---|---|---|
| Cấp token | com-service ký **RS256** bằng `JWT_PRIVATE_KEY`; access/refresh phân biệt bằng claim `type` | `clt-com/com-service/src/module/auths/auth.service.ts` |
| Xác thực ở BFF | `RestAuthGuard` (`APP_GUARD`), chỉ nhận `Authorization: Bearer`, verify bằng `JWT_PUBLIC_KEY`, yêu cầu `type==='access'` và `exp` | `acc-bff/src/auth/` |
| Xác thực ở service | `GrpcJwtGuard`: có bearer thì **bắt buộc hợp lệ**; không có bearer thì chấp nhận `x-service-token` khớp `INTERNAL_SERVICE_TOKEN` (so sánh `timingSafeEqual`) | `acc-service/src/infrastructure/guards/grpc-jwt.guard.ts` |
| Tenant | claim `usrCoCd` → `acc_<coCd>` | `acc-service/src/utils/schema.util.ts` |
| Phân quyền menu/role | com-bff dùng guard permission gọi `PermissionService.checkUserPermission`; **acc-bff không có guard theo menu/role**, acc-fe chặn bằng `RequireMenuAccess` | `com-bff/src/common/guards`, comment trong `acc-fe/src/remote/AccountingApp.tsx` |
| Bảo mật mật khẩu DB | `DB_PASSWORD` dạng `enc:`+base64, giải mã AES-256-GCM bằng `DB_SECRET_KEY` rồi xóa khỏi env | `acc-service/src/config/load.ts` |

⚠️ Hệ quả đáng ghi nhận: phân quyền theo menu/role **chỉ được thực thi ở frontend** cho phần ACC [Đã xác minh theo comment trong `AccountingApp.tsx` và việc acc-bff không có guard tương ứng]. Chưa kiểm tra liệu có kiểm tra quyền khác ở tầng service.

---

## 7. API và tích hợp

| Kênh | Mô tả | Bằng chứng |
|---|---|---|
| REST (FE → BFF) | acc-bff **761** decorator `@Get/@Post/@Put/@Patch/@Delete` (đếm lại bằng script), 122 controller; route dạng `accounting/<resource>` | `acc-bff/src/presentations/` |
| gRPC (BFF → service) | acc-bff tự gắn metadata: `authorization`, `accept-language`, `x-corp-code`, `x-memb-busnpers-no`, `x-prdno`, `x-client-ip`, `x-service-token`; deadline 5 phút | `acc-bff/src/infrastructure/grpc/auto-metadata-grpc-client.factory.ts` |
| gRPC (acc-service → COM) | client cho admin-user, administrative, audit-log, common-code, employee, organization | `acc-service/src/infrastructure/grpc/com-client/` |
| SSE | Hộp thư thông báo thời gian thực `GET /notification-inbox/stream` (com-bff), nguồn `pg_notify('ntfc_in_app')` | `com-bff/docs/realtime-in-app-notifications.md` |
| Swagger | `/api/docs` (acc-bff, com-bff) | `swagger.setup.ts` |
| Email | `nodemailer` qua SMTP (ntfc-service) | `ntfc-service/package.json` |
| Web push | `web-push` + VAPID | `ntfc-service` |
| Tra cứu mã số thuế | `axios` trong `acc-bff/src/domains/partner/tax-lookup.service.ts`, cấu hình `TAX_LOOKUP_API_URL`/`TAX_LOOKUP_API_TOKEN`. Comment trong file: đây là **proxy tới API tra cứu MST nội bộ của InfoERP**, không phải API công khai của Tổng cục Thuế; tham chiếu `ACMA10200000` (R23) | [Đã xác minh] `tax-lookup.service.ts`, `acc-bff/config/dev.json` |
| Hóa đơn điện tử | **Chỉ ở legacy** (BKAV, Viettel SInvoice, FPT, EasyInvoice, MInvoice, VNInvoice…). Hệ mới: **không có tích hợp nhà cung cấp**; `acc-service` chỉ khai báo hằng tên bảng `AC_EINV_H_T` (`src/constants/tables.constants.ts:279`) và không có HTTP client nào gọi ra ngoài (không có `axios`/`HttpService`/`fetch(` trong `acc-service/src`) | [Đã xác minh] `infoplus_accounting/CLAUDE.md` (legacy); `grep` trên `acc-service/src` (hệ mới) |
| Firmbanking | Legacy có nhóm `65_Firmbanking`. Hệ mới: không có tích hợp ngân hàng; chỉ có guard `hasFirmBankTransfer` để **cảnh báo `FIRMBANK_REFERENCED`** khi xóa chứng từ đã được tham chiếu bởi giao dịch firmbanking | [Đã xác minh] `acc-service/src/domains/*` (bank-payment, bank-customer-receipt, cash-ledger…) |
| HRM | acc-fe gọi `VITE_HRM_BFF_URL`, `VITE_HRX_API_URL` (backend Spring) trực tiếp | `acc-fe/src/services/api/gateway.ts` |

## 8. Messaging

- **Kafka** (apache/kafka 4.3.1, KRaft đơn nút ở uat/prod; broker dev ở `10.0.68.109:9092`).
- Topic dạng `clv.<env>.<module>.<stream>` (ví dụ `clv.dev.com.user`, `.hrm.employee`, `.hrm.batch`, `.hrm.leave`, `.hrm.announcement`); khóa message `coCd:entityId`; envelope JSON `{coCd, srcMdlCd, eventId, eventType, occurredAt, payload}` (`clt-ntfc/ntfc-service/docs/contracts/kafka-domain-event.md`).
- **Outbox**: com-service ghi bảng `{schema}.com_evnt_otbx` rồi cron 10 giây đẩy lên Kafka (`clt-com/com-service/docs/com-event-outbox.md`).
- **Idempotency**: acc-service lưu `public.consumed_events` để bỏ qua sự kiện đã xử lý.
- **Retry/DLT**: consumer HRM của com-service có topic `.DLT`, 3 lần thử, delay 5 giây.
- Redis: com-bff doc ghi "Redis đã được gỡ khỏi platform (2026-09)" cho realtime, nhưng compose uat/prod vẫn có service `redis` → [Chưa thống nhất; cần xác nhận].

## 9. Testing

| Repo | Framework | Số file | Ghi chú |
|---|---|---|---|
| acc-service | Jest 30 + ts-jest (`rootDir: src`, `*.spec.ts`) | 334 | 275 trong `domains`, 52 trong `infrastructure`; 1 e2e (`test/app.e2e-spec.ts`) |
| acc-bff | Jest 30 | 33 | |
| acc-fe | Vitest 3.2, `environment: node` | 319 | `src/**/__tests__/**/*.test.{ts,tsx}`; chỉ hàm thuần [Giả định từ config] |
| com-service | Jest 29 | 71 | + 1 e2e |
| com-bff | Jest | 16 | |
| com-fe | Vitest | 29 | |
| ntfc-service | Jest 29 | 31 | |
| clt-common-fe | Vitest + Storybook | 53 test, 72 stories | |
| acc-proto, ntfc-proto, host-fe | — | 0 | proto dùng `buf lint`/`buf breaking` |

Chưa chạy bộ test nào trong đợt khảo sát này → **không có số liệu độ phủ** (coverage).

## 10. DevOps và triển khai

- **Container**: mỗi service có `deployment/Dockerfile.dev`; image `harbor.cyberlogitec.com.vn/erp/<service>:<branch>`. Mạng docker `saas-<env>` (external).
- **Compose** (`clt-deployment/compose/docker-compose.{dev,test,uat,prod}.yml`): dev 15 service (host-fe 3000, acc-fe 3001, acc-bff 9098, acc-service 45072, com-bff 9091, com-service 50051, ntfc-service 50068, file-bff 9095, file-service 4000, sale-bff 9097, sale-service 45073, sale-fe 3003, hrm-core 9099→8080, hrm-fe 3004, hrm-redis); uat 20; prod 19; test 13.
- **Cấu hình chia 2 lớp, không merge ở pipeline**: `shared.json` của `clt-deployment` (mount `/config/common.json`) + `config/<env>.json` của từng service (mount `/config/env.json`); `src/config/load.ts` merge lúc chạy, biến môi trường có sẵn thắng cả hai.
- **Nginx** (`clt-deployment/nginx/{uat,prod}.conf`): TLS kết thúc ở edge proxy; `:3000` phục vụ host-fe và proxy `/com-bff/`, `/acc-bff/`, `/sale-bff/`, `/file-bff/`; `:4000` proxy tới Garage S3 (`garage:3900`); tắt buffering cho com-bff (SSE).
- **CI GitLab**: `validate` (compose config, `jq` kiểm shared.json, `nginx -t`) → `deploy` (`sync-stack`); template cho service: `build-image-<env>` → `deploy-<env>` → `cleanup-<env>`. Ánh xạ nhánh: `develop`→dev, `test`→test, `uat`→uat, `master`→prod (README ghi prod là "future"; chưa có `templates/.gitlab-ci-prod.yml`).
- **Chạy local**: `ecosystem.config.js` (pm2) cho 5 tiến trình, bỏ qua `yarn` để tránh lỗi `spawn EINVAL` trên Windows (CVE-2024-27980); `tools/` là dashboard điều khiển service (cổng 4000, **trùng số cổng** với file-service của compose nhưng thuộc môi trường khác).
- **Lưu trữ file**: Garage v2.0.0, 1 nút, `replication_factor=1`, LMDB; file-service tạo bucket theo tenant qua admin API (`{FILE_STORAGE_PROJECT}-{co_cd}-bucket`).

## 11. Không có bằng chứng (đừng ghi vào hồ sơ nếu chưa xác nhận)

- GraphQL ở acc-bff (không có), Prisma/Sequelize/Knex (không có), Redux, Next.js (chỉ nhắc ở tài liệu port cũ), Elasticsearch, Kubernetes, Terraform.
- Tích hợp nhà cung cấp hóa đơn điện tử và tích hợp ngân hàng/Firmbanking ở **hệ mới** (đã `grep` `acc-service/src`: không có client gọi ra ngoài; chỉ có tên bảng `AC_EINV_H_T` và guard cảnh báo firmbank). Các tích hợp này **chỉ tồn tại ở legacy**.
- Coverage test: chưa chạy test nên chưa có số liệu.
- Monitoring/APM, logging tập trung: **chưa khảo sát** (không phải "không có"). Một lần `grep` tên thư viện (sentry|prometheus|opentelemetry|winston|pino) trong `acc-service/src` chỉ trả 1 file, nhiều khả năng là khớp chuỗi con ngẫu nhiên, chưa mở kiểm tra.
