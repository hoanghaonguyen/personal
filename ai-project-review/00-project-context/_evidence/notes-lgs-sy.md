# Audit kỹ thuật: LGS (Logistic) và SEOYOUNG

Phạm vi: chỉ đọc. Gốc workspace `d:\HoangHao\CLV\SAAS_Internal\` (viết tắt `~`).
Ngày audit: 2026-11-28 (commit mới nhất quan sát được: 2026-05-18).
Ký hiệu: **[ĐX]** = Đã xác minh (có file:dòng), **[GĐ]** = Giả định / suy luận.

---

## 0. Tóm tắt điều hành

1. **LGS = module "Logistics" của MES/MRP SaaS, thực chất là nghiệp vụ XUẤT/NHẬP KHẨU hàng hoá cho nhà máy**, gồm 2 nửa: *Import* (PO nhập khẩu, booking nhập, inbound nội địa/quốc tế, giá vật tư) và *Export* (booking xuất, CO list, khai báo hải quan, BOM consume/update, payment, shipment plan/calendar, target detail). Remote service là `saas-domain-importing-logistic` nhưng code đã vượt xa "importing": phần Export lớn hơn Import. [ĐX] `saas-lgs-service/src/domains/{import,export}`.
2. **LGS không có BFF riêng.** FE LGS gọi `NEXT_PUBLIC_BFF_URL/graphql`; resolver LGS nằm trong repo `saas-bff` (`saas-bff/src/presentations/logistics`, `saas-bff/src/domains/logistics`) rồi gRPC sang `saas-lgs-service` (port mặc định 50057). [ĐX] `saas-bff/src/domains/logistics/usecases/export-booking/export-booking.grpc.setup.ts:18`.
3. **SEOYOUNG = bộ 5 repo FORK từ stack MES/BFF (saas-bff, saas-mes-fe, saas-mes-domain, saas-protobuf), tách nhánh ~tháng 2-3/2026, để dựng một sản phẩm riêng "SEOYOUNG" (khách hàng/product line): một ERP master-data cho nhà máy (Business Partner, Warehouse + Location tree, Specification, Item, Unit, Location).** Bằng chứng fork: root commit hash trùng 100% (mục 3.1). [ĐX]
4. Phần SEOYOUNG tự phát triển thật sự rất nhỏ so với phần kế thừa: FE có 95 page nhưng **77 page là placeholder** ("Sales --> Order Page"); chỉ master-data (Business Partner/Warehouse/Specification/Item/Location/Unit) có code thật. Backend `saas-sy-service` giữ nguyên toàn bộ module MES (30+ domain) và thêm 4 domain `fcom` (business-partner, specification, user-warehouse, common).
5. Rủi ro lớn nhất tìm thấy:
   - LGS service: `EntityManager` global (không theo tenant) được inject và dùng cho `.transaction()` trong 3 service export (mục 1.4).
   - SEOYOUNG BFF: các resolver mới (spec, warehouse, business partner) **không có rule RBAC** (guard fail-open), chỉ có authentication.
   - SEOYOUNG service: gọi gRPC sang LGS **không gắn Authorization/x-service-token** (bản MES có wrapper, bản SY đã bỏ).
   - Test SY-service import đường dẫn thư mục cũ (`@/domains/customerorder/...`) trong khi code đã đổi sang kebab-case: test gãy.
   - File `env/.env*` được commit vào git ở hầu hết repo (không thấy mật khẩu DB, nhưng có IP nội bộ, endpoint, tên DB).

---

## 1. `saas-lgs-service` (LGS backend domain service)

### 1.1 Thông tin chung
| Mục | Giá trị | Bằng chứng |
|---|---|---|
| Remote | `http://gitlab.cyberlogitec.com.vn/clv-factory/saas/saas-domain-importing-logistic.git` | `git remote -v` |
| Lịch sử | 655 commit, 2024-02-20 (`c319c72 Initialize project`, hien.lnt) đến 2026-05-18 (`a5bff8e Update WMS`) | `git rev-list/log` |
| Nhánh | develop (HEAD), production, uat | `git branch -a` |
| Hoạt động 2025-2026 | 241 commit từ 2025-01-01; nhiều commit "Update ENV/Library/Security" tháng 5/2026 | `git log` |
| Tác giả chính | hieu.nguyen 78, Nam Nguyen Ngoc 56, phuc.dao 42, Thanh Quach 39... | `git shortlog` |
| Loại ứng dụng | NestJS **gRPC microservice thuần** (không HTTP): `NestFactory.createMicroservice` | `src/main.ts:5-8` |
| Nghiệp vụ | Xem 1.3 | |

### 1.2 Tech stack (package.json)
[ĐX] `saas-lgs-service/package.json`: NestJS 10.2.10 (`@nestjs/common/core`), `@nestjs/microservices` ^10.3.0 + `@grpc/grpc-js` ^1.9.14, `@nestjs/typeorm` ^10.0.1 + `typeorm` ^0.3.20 + `pg` ^8.11.3, `@nestjs/jwt` ^11.0.2 (RS256), `@nestjs/graphql`/`@apollo/server`/`graphql` có khai báo nhưng **không dùng trong service** (service chỉ gRPC; [ĐX] app.module không import GraphQLModule), `@nestjs/swagger` ^7.2.0 (không thấy dùng), `@nestjs/axios`, `lru-cache` ^7.18.3, `nestjs-typeorm-paginate`, `@faker-js/faker` (production dependency, không thấy cần), `class-validator`. Proto: `@clv-factory-saas/saas-protobuf` **0.1.67** (registry GitLab). Test: jest 29 + ts-jest. Lint: eslint 8 + prettier 3 + husky (`pre-commit: yarn lint:fix`). TypeScript ^5.3.3. Node 20 (Dockerfile).
**Không có** `@nestjs/passport`; auth tự viết bằng guard.

### 1.3 Cấu trúc và module THẬT SỰ có
Entry: `src/main.ts` -> `AppModule` (`src/app.module.ts:21-55`) -> `getGRPC()` (`src/helpers/setup.ts:3-60`, port `PORT` mặc định 50057, nạp proto từ `node_modules/@clv-factory-saas/saas-protobuf/dist`).
Global: `GrpcJwtGuard`, `ValidationPipe(whitelist, transform)`, `UserContextInterceptor` (`main.ts:17-25`).

| Nhóm | Module (thư mục `src/domains/...`) | Nội dung đã đọc |
|---|---|---|
| Import | `import/purchasing-order` (825 dòng service) | PO nhập khẩu: create, list oversea/domestic, update inbound POs, refresh giá, cập nhật material info. Bảng `lgs_imp`. |
| Import | `import/booking` (334) | CRUD booking nhập + booking detail, refresh giá. Bảng `lgs_imp_bkg`, `lgs_imp_bkg_dtl`. 2 chỗ `// TODO` + `throw NotFound` (`booking.service.ts:62,75`). |
| Import | `import/inbound` (98) | Oversea inbound list/export/detail/update. |
| Import | `import/material` (31) | Danh sách material. |
| Export | `export/booking` (service 632, dto 1162) | Export booking (`lgs_exp_bkg`), booking detail, customs declaration (`lgs_exp_bkg_cstms`), recall, confirm SKU, shipment plan, shipment plan report, target detail, confirmation/recall history. 17+ RPC trong `exportBooking.controller.ts`. |
| Export | `export/customerOrder` | upsert CO từ MRP/MES, hoàn tất khai báo hải quan, lấy country list từ MRP. |
| Export | `export/bomConsume` (495), `export/bomUpdate` (385) | Định mức tiêu hao (BOM consume) theo CO/SKU/material, cập nhật hàng loạt, lấy dữ liệu từ MRP. |
| Export | `export/materialInfo`, `export/payment` (+`paymentdetail`) | Material info; payment (create/get/list/update/generate id/calculate paid qty). |
| Tích hợp ra | `connectSevices/mes` (outbound upsert), `connectSevices/mrp` (6 gRPC client: bomConsume, bomUpdate, country, sku, materialInfo, purchasing-order-detail) | Tên thư mục viết sai chính tả `connectSevices` (thiếu `r`). |
| Saga | `saga-integration/{customer-order,purchasing-order}` + `saga-log.repository.ts` | Handler phía LGS của saga MRP->LGS: forward + compensate, idempotent qua bảng `lgs_saga_log`. Orchestrator nằm ở `saas-mrp-bff/src/domains/lgs-integration` [ĐX]. |

### 1.4 Auth / AuthZ / Multi-tenant [ĐX]
- **AuthN**: `GrpcJwtGuard` (`src/infrastructure/guards/grpc-jwt.guard.ts`) verify JWT RS256 (`JWT_PUBLIC_KEY`, `app.module.ts:27-30`). Đường thứ hai: header `x-service-token` so với `INTERNAL_SERVICE_TOKEN` bằng `timingSafeEqual` (dòng 42-46). Token hợp lệ -> `metadata.user = payload` (dòng 55-57). Nếu token sai nhưng `x-service-token` đúng thì cho qua (dòng 59). Không có `@Public()` nào được dùng (`grep @Public` chỉ ra định nghĩa decorator).
- **AuthZ**: không có RBAC ở service; quyền xử lý ở BFF (`MESPermissionGuard` trong saas-bff). [GĐ] cho LGS BFF.
- **Multi-tenant = database-per-tenant + schema**: `UserContextInterceptor` (`src/infrastructure/interceptors/user-context.interceptor.ts`) lấy `usrCoCd` từ JWT (dòng 140-148), chuẩn hoá lowercase và chỉ cho `[a-z0-9_]+` (dòng 152-156), rồi `TenantDataSourceManager.getDataSource` (`src/infrastructure/tenant/tenant-datasource.manager.ts:52-53`): `database: saas_${tenant}`, `schema: tenant`, LRU 30 tenant / 10 phút, pool 3/tenant. Mỗi request mở `queryRunner` + `startTransaction`, commit/rollback sau handler (interceptor dòng 80+), lưu `manager` trong `AsyncLocalStorage` (`src/utils/user-context.ts`). Repository lấy manager qua `AbstractRepository.manager` (`abstract.repository.ts:~38-44`).
- Bearer token của request được chuyển tiếp sang MES/MRP qua `createServiceTokenGrpcClient` (`src/infrastructure/grpc/with-service-token.factory.ts`), có timeout mặc định 10s (`GRPC_CALL_TIMEOUT_MS`).
- **Rủi ro R1 (cao) [ĐX cấu trúc, GĐ hành vi runtime]**: `ExportBookingService`, `ExportBomConsumeService`, `ExportCustomerOrderService` inject `EntityManager` global (`exportBooking.service.ts:128`, `exportBomConsume.service.ts:55`, `exportCustomerOrde.service.ts:45`) và gọi `this.entityManager.transaction(...)` (ví dụ `exportBooking.service.ts:532,548,566`, `exportBomConsume.service.ts:156,279,342`, `exportCustomerOrde.service.ts:74`). `EntityManager` này thuộc kết nối mặc định của `TypeOrmModule.forRootAsync` (`repositories.module.ts:63-75`: `database: DB_NAME`, không `schema`), KHÔNG phải tenant datasource. Repository nhận `em` rồi dùng `em.getRepository(...)` (ví dụ `bom-consume.repository.ts:~184,219`), nghĩa là các bước confirmSku / save BOM / upsert CO chạy trên DB mặc định, ngoài transaction của request. Với tenant không phải DB mặc định thì dữ liệu có thể ghi sai DB/bảng. Cần đối chiếu với DB thực.
- **R2**: `getSchemaByUsrCoCd` ánh xạ CLT/CLV -> `public` (`src/utils/schema.util.ts`) nhưng interceptor bỏ qua kết quả này và dùng `saas_<tenant>` cho mọi tenant (interceptor dòng 87, 152). Hai quy ước tồn tại song song. [ĐX]
- **R3**: `extractUserInfo` -> `extractUserContext(metadata, false)` chỉ decode (không verify) JWT (`interceptor:148`, `utils/extract-user-context.ts:~25`). Chấp nhận được vì guard đã verify trước, nhưng đường "service-token + JWT sai chữ ký" (guard dòng 55-59) sẽ cho phép tenant lấy từ token chưa được xác thực khi caller có service token. [ĐX]; chấp nhận như thiết kế nội bộ nhưng nên ghi nhận.
- FE gửi `coCd: UserHelper.getCoCd()` trong request body (`saas-lgs-fe/.../booking-detail/[rqstId]/page.tsx:~398-402`) trong khi tenant thật lấy từ JWT: hai nguồn `coCd`, service dùng `request.coCd` để lọc SQL (`exportBooking.service.ts:383+` `recallExpBkg`). Không thấy kiểm tra `request.coCd` == tenant. [ĐX] cho thiếu kiểm tra; ảnh hưởng thực tế [GĐ].

### 1.5 Database
- Engine: PostgreSQL (`pg`), TypeORM 0.3.20, `SnakeNamingStrategy` (`infrastructure/postgresql/datasource/naming.strategy.ts`), `synchronize:false`, `logging:true` (log toàn bộ query ở production: `tenant-datasource.manager.ts:56`).
- 14 entity (`entities/index.ts`): `lgs_imp`(36 cột), `lgs_imp_bkg`, `lgs_imp_bkg_dtl`, `lgs_exp_bkg`, `lgs_exp_bkg_dtl`, `lgs_exp_bkg_his`, `lgs_exp_bkg_cstms`, `lgs_cust_ord`, `lgs_exp_bkg_pln`, `lgs_bom_csm`, `lgs_pay`, `lgs_pay_dtl`, `mrp_cate_info_mig`, `lgs_saga_log` (unique `uq_lgs_saga_log_step(sagaId, step, direction)`, index `idx_lgs_saga_log_trace`). Tên bảng/cột viết tắt kiểu legacy (`constants.ts:3-120`, ví dụ `ord_qty`, `ttl_ib_qty`, `splr_cd`). Quan hệ ORM ít (`@OneToMany/@ManyToOne` chỉ ở ~7 entity).
- **Migration: không có file migration nào** (`git ls-files | grep migrat` rỗng) dù `package.json` có script `dbm:add/run/revert` và `repositories.module.ts:76` trỏ `__dirname/migrations`. Schema do bên ngoài (DBA/COM) quản lý. [ĐX] cho việc thiếu file; [GĐ] cho "bên ngoài quản lý".
- ORM vs raw SQL: `createQueryBuilder` 58 lần, raw `.query(` 79 lần (4 repository: booking-detail, inbound, lgs-cus-decl-exp, mrp-duplicated-data). Tức raw SQL nhiều hơn QB; cần review SQL injection (chưa kiểm từng câu). [ĐX] số liệu.
- `docs/TYPEORM.md` nhắc script `yarn migration:create` không tồn tại (package.json chỉ có `dbm:*`). [ĐX]

### 1.6 Giao tiếp
- Vào: gRPC (package `app.logistics.import.*`, `app.logistics.export.*`, `app.logistics.integration.v1`) từ `saas-bff` (`LGS_GRPC_ENDPOINT`, default `0.0.0.0:50057`), saga từ `saas-mrp-bff`.
- Ra: gRPC -> MES `MES_GRPC_ENDPOINT` (50056, `app.mes.outbound.service.v1` `UpsertOutbound`, file `connectSevices/mes/usecases/outbound/outbound.grpc.setup.ts`) và -> MRP `MRP_GRPC_ENDPOINT` (50054, các `*.grpc.setup.ts` trong `connectSevices/mrp/usecases`).
- Không REST, không broker. `@Controller('export-booking')`/`@Post('V1')` trong controller chỉ là decorator thừa vì transport gRPC (cosmetic).

### 1.7 Trace tính năng (FE -> BFF -> gRPC -> Service -> DB)
**A. Recall Export Booking** [ĐX]
1. FE `saas-lgs-fe/src/app/(home)/export/booking-detail/[rqstId]/page.tsx:163-164` (`useMutation(QueriesExportBooking.mutation.recallExpBkg)`), gọi tại ~396-402 với `{rqstId, coCd, stsCd}`; sau đó `createRecallHistory`.
2. Mutation định nghĩa `saas-lgs-fe/src/graphql/client.graphql:928` -> endpoint `NEXT_PUBLIC_BFF_URL/graphql` (`src/graphql/client.ts:15`).
3. BFF `saas-bff/src/presentations/logistics/resolvers/export/bookingList/booking-list.resolver.ts:165-171` -> `ExportBookingService.recallExpBkg` (`.../services/export/booking/booking.service.ts:144-148`) -> usecase gRPC `.../usecases/export-booking/domain.logistics.export.usecase.booking-list.service.ts:363-369`.
4. LGS `exportBooking.controller.ts` -> `ExportBookingService.recallExpBkg` (`exportBooking.service.ts:383-462`): kiểm tra status khớp, mọi CO phải APPROVED/COMPLETED, nếu PLANNED thì không được có `actShpQty>0`; đổi trạng thái qua `lsgExpRepository.updateStatusExpBkg` (STATUS_PRE_RECALL); nếu PLANNED -> gọi MES `upsertOutbound(EDITING)` (dòng 450) và `throw RpcException` nếu MES fail để rollback transaction request.
5. DB: `lgs_exp_bkg`, `lgs_exp_bkg_dtl`, `lgs_cust_ord` (tenant DB). 
Ghi chú: ở `updateExpBkg` việc gọi MES là fire-and-forget với `.catch(console.error)` (`exportBooking.service.ts:244-245`) -> lỗi MES bị nuốt.

**B. Confirm SKU (BOM consume)** [ĐX] `exportBooking.service.ts:488-585`: kiểm `ordBomStsCd` (NEW/IN_PROGRESS), CO phải COMPLETED/APPROVED, lấy BOM từ MRP (`iMrpBOMService.getMrpBomConsume`), 2 transaction liên tiếp trên `this.entityManager` (R1) để chuyển NEW->IN_PROGRESS->CONFIRMED, upsert `lgs_bom_csm`. Lỗi trả `{success:false, mgs}` (nuốt exception).

**C. Saga MRP->LGS customer order** [ĐX] `saga-integration/customer-order/customer-order.controller.ts:18-42` (4 `@GrpcMethod`) -> `customer-order.service.ts:39-61` `recordForward` (`saga-log.repository.ts`): đọc `lgs_saga_log` theo (sagaId, step, FORWARD); nếu COMPLETED trả cache (idempotent); nếu không thì thực thi, upsert snapshot; `recordCompensate` (dòng 95-107) khôi phục từ snapshot. Orchestrator ở `saas-mrp-bff/src/domains/lgs-integration/usecases/customer-order/customer-order.service.ts`.

### 1.8 Test, CI, deploy
- Test: 1 file `src/domains/__tests__/purchasing-order.service.spec.ts` (66 dòng). `yarn test` dùng `test/jest-e2e.json` với `testRegex ".test.ts$"` -> **chạy 0 test** (file duy nhất là `.spec.ts`); `test:cov` dùng jest config trong package.json (rootDir `src`, `.spec.ts`) mới chạy được. [ĐX] Thư mục `test/` chỉ có `jest-e2e.json`. README ghi "pass 80% cases" nhưng không có.
- CI: `.gitlab-ci.yml` include `deployment/.gitlab-ci-dev.yml` và `-uat.yml` (production/test comment). Build docker (`deployment/Dockerfile.dev|prod`), push registry, `docker run` trên runner tag `saas-be-dev`, `envsubst < env/.env.template > .env`, memory 2g/cpu 1.0. Không có stage test/lint trong CI (chỉ build/deploy/clean). Dockerfile.prod: multi-stage node:20-alpine, user `node`, tini, HEALTHCHECK `wget http://localhost:PORT` (service là gRPC thuần nên healthcheck HTTP sẽ luôn fail; [GĐ] chưa chạy thực tế) [ĐX nội dung].
- Env: `env/.env.dev`, `.env.local`, `.env.template` **được commit** (`git ls-files env`). `.env.dev` có PORT, DB_HOST/PORT/NAME/USERNAME, MES/MRP endpoint (IP nội bộ), SYSTEM_USER_ID; **không thấy DB_PASSWORD, JWT, INTERNAL_SERVICE_TOKEN** (chỉ đo độ dài giá trị, không in).
- Chất lượng: TODO 4 chỗ, `console.*` 21 chỗ, `dist/` có trong working tree (đã .gitignore). `faker`, `swagger`, `graphql`, `apollo` thừa trong dependencies. Tên `connectSevices`, `lsg-exp` (đảo `lgs`), `exportCustomerOrde.*` (thiếu `r`) viết sai chính tả.

---

## 2. `saas-lgs-fe` (LGS frontend)

### 2.1 Thông tin chung
| Mục | Giá trị |
|---|---|
| Remote | `.../saas/saas-fe-logistic.git` |
| Lịch sử | 769 commit, 2024-02-06 (`69db623 Initialize project`, hien.lnt) đến 2026-05-15 (`6dae678 Upload File`, Dai Ho) |
| Nhánh | develop, production, uat, update-saas |
| Người dùng | Nhân viên logistics/xuất nhập khẩu của nhà máy (tenant), mở từ portal (`NEXT_PUBLIC_PORTAL_URL`), site module `LGS` (`src/constant/common.ts:2-3`) |

### 2.2 Tech stack [ĐX] (`saas-lgs-fe/package.json`)
Next.js **^16.2.3** (App Router, Turbopack `next dev --turbopack`), React **^19.0.5**, TypeScript ^5.2.2, Apollo Client **3.8.8** + `@apollo/experimental-nextjs-app-support` ^0.5.2, GraphQL codegen (`@graphql-codegen/*`, typed-document-node, near-operation-file, typescript-msw), TanStack Table ^8.11.7 (34 file), Zustand ^4.5.2 (4 file; chỉ `stores/menuStore.ts` + vài store), Tailwind **3.3.5**, flowbite-react ^0.9.0 (49 file), Radix UI (11 file), shadcn-ui ^0.8.0, `@clt-saas-ui/saas-common-ui` 0.1.38 (28 file; thư viện UI chung của công ty = `~/saas-common-ui`), i18next ^25 + react-i18next ^16, exceljs ^4.4.0 (export/import excel), jest 29 + Testing Library + msw 1.2, Cypress ^13.6.4 (component test), eslint 9 flat config + prettier + husky + lint-staged. `.nvmrc` = v18.16.0 **mâu thuẫn** với Next 16 (cần Node >= 20.9) và Dockerfile `node:20-alpine`.
Dependency `antd ^6.3.1` được khai báo nhưng **không có import nào** trong `src` (grep rỗng) -> dependency chết. Nhiều bộ UI cùng tồn tại (flowbite, radix, shadcn, saas-common-ui, headlessui, styled-components x2).

### 2.3 Cấu trúc và tính năng THẬT
Entry `src/app/layout.tsx` (ApolloWrapper + I18nextProvider + LanguageGate), `src/app/(home)/layout.tsx` (Sidebar + MenuBar). Route group `(home)`:
- Import: `po-list` (+ `domestics/[inbound-no]`), `inbound-list`, `inbound-detail`, `booking-list`, `booking-detail/[bkg-id]`, `booking-detail/add-booking`.
- Export: `export-booking-list`, `booking-detail/[rqstId]` (**2092 dòng**, một file), `booking-detail/add-exp-booking`, `exp-by-co`, `bom-consume`, `bom-update`, `payment`, `shipment-calendar` (day/week/month), `shipment-plan-report`, `target-detail`.
- **Stub/chết [ĐX]**: `app/login/page.tsx` (`handleLogin = async () => {}`, dòng 10), `export/po-list/page.tsx` (`function ExportPoList() {}`, hàm rỗng), `import/[slug]/page.tsx` (`<div>My Post: {slug}</div>`), `app/(home)/export/payment/mock-api.ts` (không ai import), `constant/menu-mapping.ts` (`MENU_MAPPINGS = []`), `presentation/atoms/table/*` có `//TODO`.
- GraphQL: 68 operation trong `src/graphql/client.graphql` (types sinh ra 14.041 dòng ở `client.generated.ts` + `types.generated.ts`); `graphql/queries/<feature>/index.ts` gom Document theo feature. Có thư mục `queries/inbount` (sai chính tả) song song `queries/inbound`.
- State: Apollo cache (`fetchPolicy: network-only`, `client.ts:55-59`) + Zustand cho menu; i18n tải bản dịch từ BFF (`useLanguage.ts`, cache `localStorage` key `translation_cache_lgs`).

### 2.4 Auth FE [ĐX]
- `src/proxy.ts` (middleware Next 16): chỉ kiểm tra **tồn tại** cookie `hcUserData` (JSON parse), thiếu -> redirect về portal. Không verify token ở FE.
- Token đọc từ cookie `token` bằng `document.cookie` (JS-readable, không HttpOnly) và gắn `Authorization: Bearer` (`src/graphql/client.ts:26-42`). **`console.log('Auth Token:', token)` ở `client.ts:34` ghi token ra console** (rò rỉ token vào log trình duyệt). 
- `UserHelper` (`presentation/constants/userHelper.ts`) decode JWT bằng `atob` (không verify) để lấy `usrCoCd`; đọc `tokenData?.usrid` trong khi payload định nghĩa `usrId` (`types/cookie-user.ts`) nên nhánh này luôn rơi về cookie `hcUserData` (bug nhỏ). [ĐX]
- Phân quyền: `errorLink` chuyển `/unauthorized` khi GraphQL `FORBIDDEN` (`error.link.ts:10`). Menu lấy qua query `getMenuByRole` / `getApplicationMenuByUserId` (`queries/menus.ts`).

### 2.5 Test / CI / Deploy
- Test: Jest cấu hình (`jest.config.js`, msw handlers trong `__mocks__`) nhưng **0 file `.test/.spec`**; chỉ 5 Cypress component test (`*.cy.tsx`: bookingDetailSearchBar, badge, datepicker, tab, flowbite-table). Thư mục `cypress/e2e` chỉ là mẫu mặc định (1-getting-started, 2-advanced-examples). [ĐX]
- CI: `.gitlab-ci.yml` include dev + uat (`deployment/.gitlab-ci-*.yml`). Dockerfile.prod node:20-alpine multi-stage, `yarn start` (`next start`), không `output: 'standalone'` (`next.config.mjs`). `env/.env.dev|.development|.local|.staging|.template` đều commit (chỉ URL, domain `.localhost.saas`, `NEXT_PUBLIC_SITE_MODULE=LGS`, PORT 3007).
- Chất lượng: `console.log` 38 chỗ ngoài file generated; 3 `eslint-disable/ts-ignore`; docs (`docs/CODEGEN.md`) tham chiếu đường dẫn cũ `src/infrastructure/graphql` (thực tế `src/graphql`). Các page lớn (2092 dòng, 975 dòng) khó bảo trì.

---

## 3. SEOYOUNG: tổng quan, quan hệ với MES/BFF

### 3.1 SEOYOUNG là gì [ĐX]
Bằng chứng fork (root commit trùng hash; remote khác):

| Repo SY | Remote (SY) | Root commit | Repo gốc có cùng root | Chung / tổng commit (`rev-list --all`) | Commit chung gần nhất (theo HEAD SY) |
|---|---|---|---|---|---|
| saas-sy-bff | `saas/saas-sy-bff.git` | `a60ca93` 2024-01-29 | saas-bff (cũng saas-mrp-bff, saas-wms-bff) | 1005 chung / SY 1043, gốc 1041 | `1644732` 2026-03-04 "SaaS-0: Deploy Service" |
| saas-sy-api | `saas/saas-sy-api.git` | `a60ca93` | saas-bff | 1002 / 1004 | `ab6de5a` 2026-02-23 "Tenant per Database" |
| saas-sy-fe | `saas/saas-sy-fe.git` | `81bc7eb9` 2024-01-26 | saas-mes-fe | 1798 / 1868 | `b13aee39` 2026-03-05 "apply sidebar and navbar for mes" |
| saas-sy-service | `saas/saas-sy-service.git` | `ef545a0` 2024-01-29 | saas-mes-domain | 1242 / 1282 | `cf160d8` 2026-03-04 "Deploy Service" |
| saas-sy-protobuf | `saas/saas-sy-protobuf.git` | `f0a05b73` 2024-01-29 | saas-protobuf | 1020 / 1049 | `ea61cd90` 2026-03-08 "Version Packages" |

=> Là **bản clone giữ nguyên lịch sử** (copy repo + đổi remote) rồi phát triển tiếp, không phải dự án mới. Điểm tách ~**2026-02-23 đến 2026-03-08**. Commit SEOYOUNG riêng đầu tiên: "Update SEOYOUNG" 2026-03-16 (Dai Ho).
- Số commit riêng sau tách: sy-bff 28, sy-service 33 (các nhánh local); chủ đề: Business Partner (Thy Tran, Dai Ho, Jimmy Nham), Warehouse + location (Bao Phan, Thanh Nguyen Danh, Nam Nguyen, Hien Cao), Specification CRUD "by template" (Dai Ho, thytran, Hao Nguyen), CI/CD UAT, ESLint/sonarjs.
- "SEOYOUNG" xuất hiện làm **site/module code** (`saas-sy-fe/src/constant/common.ts:1 DEFAULT_SITE_MODULE='SEOYOUNG'`, `saas-sy-bff/.../domain.com.usecase.menu.service.ts:26 DEFAULT_MODULE='SEOYOUNG'`), i18n key `seoyoung.*`, banner `[SEO YOUNG - BFF]`, `[SEO YOUNG - API HUB]` (`saas-sy-api/src/main.ts`). [GĐ] SEOYOUNG là tên khách hàng/product line (README: "SEOYOUNG product line"); repo không nêu ngành của khách hàng. Menu FE kiểu ERP Hàn Quốc (sales/purchase/inventory/production/quality/cost-accounting/claim).
- Hệ quả: SY phụ thuộc thêm hệ **COM** (`@clv-factory-com/factory-com-protobuf` 0.8.64; JWT ký bởi `factory-com-backend-service`, README bff/api/service) và proto namespace mới `app.fcom.*`.

### 3.2 So sánh khác biệt chính (SY vs gốc) [ĐX]
| Khía cạnh | Gốc | SEOYOUNG |
|---|---|---|
| Đặt tên thư mục | không thống nhất (`customerorder`, `linepichis`, `pdahist`, `pic`, `bomConsume`) | **đổi toàn bộ sang kebab-case tường minh** (`customer-order`, `line-picture-history`, `pda-history`, `picture`, `bom-consumption`) — khớp feedback "đặt tên tường minh khi migrate" |
| Domain service | `saas-mes-domain`: MRP connect + logistic connect + `infrastructure/grpc` (service-token wrapper) | **bỏ** `connectServices/mrp` và `infrastructure/grpc`; thêm `business-partner`, `specification`, `user-warehouse`, `common`; vẫn có `connectServices/logistic` (gọi LGS) |
| Protobuf | `saas-protobuf` (có `wms`, `base/saga`, `logistics/integration`) | `saas-sy-protobuf`: thêm `app/fcom/{base,business_partner,specification,user_warehouse}`; **không** có `wms`, `saga`, `integration` |
| BFF | `saas-bff` + REST controllers + upload-file | `saas-sy-bff`: thêm `domains/wms/services/{spec,user-warehouse,common}`, resolver `spec`, `userwarehouse`, `businesspartner`, `commoncode`, `lang`, `common/uuid`, `domains/com/{companycode,admin-user,services/code-mgmt}`; bỏ upload-file, controllers REST auth |
| API | (không có repo tương đương) | `saas-sy-api` = "SAAS Public API Hub": REST + Swagger (45 controller) |
| FE | `saas-mes-fe` (màn hình MES thật) | `saas-sy-fe`: toàn bộ màn hình MES bị thay bằng khung ERP 95 page, 77 placeholder |
| Auth service | `saas-mes-domain` guard | SY guard **chỉ JWT** (không `x-service-token`) |

---

## 4. `saas-sy-service` (SEOYOUNG domain service)

- Remote `.../saas-sy-service.git`; 1114 commit; 2024-01-29 đến 2026-04-21 (`85bb84b` Hien Cao "update logic sort warehouse"); nhánh develop + feature/SY-spec-config-information (đang checkout), feature/SY-specification-detail. README tự mô tả "saas-sy-com-service ... NestJS gRPC domain service for the SEOYOUNG product line" (tên README còn là bản cũ).
- Stack [ĐX] (`package.json`): NestJS 10.2.10, `@nestjs/microservices` ^10.3, `@grpc/grpc-js` ^1.9.14, TypeORM ^0.3.18 + `pg`, `@nestjs/schedule` ^4.1.1 (cron `line-map-hist`: `@Cron('00 00 * * *')`), `exceljs`, `date-fns`, **`sequelize` ^6.37.1 (dependency thừa, không thấy dùng cùng TypeORM)**, `@clv-saas-sy/saas-sy-protobuf` **0.1.23**, ESLint 10 + `typescript-eslint` 8 + `eslint-plugin-sonarjs` 4, jest 29. Package name vẫn `@factory/domains`, license đổi "CLT".
- Entry: `src/main.ts` (gRPC microservice, port mặc định 50051, `helpers/setup.ts` liệt kê 30 package `app.mes.*`, `app.payment.*` và 4 package `app.fcom.*`). `AppModule` import 40+ module (`app.module.ts:46-94`).
- Module THẬT: (a) ~30 domain MES kế thừa nguyên (line, line-map, line-plan, customer-order(+detail/dest/plan), inbound/outbound(+detail), inventory, bom, bom-consumption, material, product, category, box, picture, role, sku-monitoring, pda-history, warehouse-outbound...) và `publicAPIs/bravo` (tích hợp Bravo, biến `BRAVO_PUBLIC_*`); (b) module mới `fcom`:
  - `business-partner` (7 RPC: list, by keyword, by id, update, set use flag, create customer, create partner; repository 1211 dòng, 59 raw `.query` trong toàn service; bảng `mdm_bp`, `mdm_bp_mgr` + `mdm_bp_sls/...` truy cập bằng raw SQL, schema nội suy `${schema}."mdm_bp_mgr"` — `business-partner.repository.ts:~388`).
  - `specification` (list/save/delete soft-delete; bảng `mdm_spec`, `mdm_spec_opt`, khoá UUID, `useFlag` Y/N qua transformer).
  - `user-warehouse` (warehouse + cây location: list, detail, subtree, check location code, save; bảng `mdm_whs`, `mdm_whs_loc`).
  - `common` (`generateUuid` bằng `SELECT gen_random_uuid()`).
- Entity: 35 file; bảng MES cũ + `mdm_*`. Migration: chỉ 2 file kế thừa (`1705596019362-migration.ts`, `1713507961355-CustomerOrderDetailSync.ts`), **không có DDL cho `mdm_*`** [ĐX]; [GĐ] DDL do COM/DBA quản lý.
- Auth/tenant: giống LGS (JWT RS256 + database-per-tenant `saas_<tenant>`, schema=tenant; `tenant-datasource.manager.ts:40-56`), **thiếu**: retry khi init DS, `SnakeNamingStrategy`, service-token; `logging: ['query','error','schema','warn','info','log']` (log mọi query). Interceptor in `console.warn` mỗi request (`[[[[ requestId ]]]] CONNECTED/COMMIT/RELEASE`). Guard `grpc-jwt.guard.ts` chỉ JWT.
- **R4 (cao) [ĐX]**: các gRPC client sang LGS (`domains/connectServices/logistic/...`, host `LGS_DOMAIN_HOST/PORT`, default port 50051 sai so với LGS mặc định 50057) **không gắn metadata** (`getService` trực tiếp, không có `createServiceTokenGrpcClient`) trong khi `GrpcJwtGuard` của LGS yêu cầu JWT hoặc `x-service-token`. Các luồng dùng: `inbound` (I_EXPORT_CUSTOMER_ORDER_SERVICE `domain.inbound.service.ts:49`), `pda-history` (`:90`); lời gọi `updateExpBkgNotCreate` ở outbound đã bị comment (`domain.outbound.service.ts:405`). [GĐ] sẽ trả UNAUTHENTICATED khi chạy thực.
- Spec "không lọc companyCode" (doc `wiki-specification-double-click-flow.md` mục 5.3): đúng là repository không lọc `co_cd` (`specification.repository.ts:64-115`), **nhưng không cần** vì cô lập theo tenant database; `companyCode` chỉ được echo lại vào response từ request (`domain.specification.service.ts:28-33`) mà không đối chiếu tenant. [ĐX]
- `getSpecificationList` **nuốt `QueryFailedError` và trả danh sách rỗng** (`specification.repository.ts:~110-113`): lỗi SQL/schema biểu hiện là "không có dữ liệu". [ĐX]
- Test: `test/` có 32 file `.test.ts` kế thừa từ MES nhưng import **đường dẫn cũ** (`@/domains/customerorder/domain.customerorder.service`, `skumonitoring`, `linemap`, `customerOrderPlan`, `pdahist`... — thư mục SY đã đổi tên) => hỏng khi chạy (kiểm bằng so khớp import với `ls src/domains`). **Không có test** cho business-partner/specification/user-warehouse. [ĐX]
- CI: `.gitlab-ci.yml` include dev, uat, **sy-uat** (`deployment/.gitlab-ci-sy-uat.yml`: runner tag `saas-sy-sy-uat`, image `saas/saas-sy-service:sy-uat`, project npm 1195). Dockerfile gốc (`Dockerfile`, legacy MES) gán secret (DB_PASSWORD, BRAVO_PUBLIC_PASSWORD, PAT token) qua `ARG`->`ENV` (lộ trong layer image) và chạy `yarn lint` trong build; `deployment/Dockerfile.sy.uat` đơn giản hơn, cũng `yarn lint` + `yarn start` (nest start, build dev-mode ở runtime). Env `env/.env`, `env/.env.local` commit; `.env.template` thiếu `INTERNAL_SERVICE_TOKEN` (không dùng), có `SERVICE_NAME`.
- Chất lượng: TODO/FIXME 18, `console.*` 16.

---

## 5. `saas-sy-bff` (SEOYOUNG GraphQL BFF)

- Remote `.../saas-sy-bff.git`; 875 commit; 2024-01-29 đến 2026-04-15 (`12f55c6` Jimmy Nham); đang ở nhánh `feature/SY-spec-config-information` (local). Package name còn `@factory/saas-bff`. README: "Aggregates data from gRPC domain services (SY, COM)".
- Stack [ĐX]: NestJS 10.2.10, `@nestjs/apollo`/`graphql` ^12.0.11 + `@apollo/server` ^4.9.5 (code-first, "Recipe" classes), `@nestjs/microservices` ^10.3, `@clv-saas-sy/saas-sy-protobuf` **0.1.21**, `@clv-factory-com/factory-com-protobuf` 0.8.64, `jsonwebtoken` ^9 (RS256), `ioredis` ^5.4.1 + `@nestjs/websockets`/`platform-socket.io` (WebSocket + Redis propagator, bật bằng `ENABLE_WS`), TypeORM + pg (khai báo, có `src/infrastructure/postgresql`), `@swc/jest`, eslint 9 + sonarjs. peerDependency `@grpc/grpc-js` 1.10.4 (cố định).
- Entry `src/main.ts` (port `PORT||9001`, banner in 9095 — hai default khác nhau, `main.ts:46,50`). `app.module.ts:25-58`: `GraphQLAuthGuard` (APP_GUARD, verify RS256 `modules/auth/jwt-auth.service.ts`) + `MESPermissionGuard` (APP_GUARD).
- gRPC client: **monkey-patch prototype ClientGrpc** trong `AppModule.onModuleInit` (`app.module.ts:63-109`) để tự gắn `authorization: Bearer <token>` từ `requestContext` (`infrastructure/grpc/auto-metadata-grpc-client.factory.ts`). Mọi gRPC đến SY dùng `SY_DOMAIN_HOST:SY_DOMAIN_PORT` (default 127.0.0.1:54001; 34 chỗ), LGS `LGS_DOMAIN_*` (12 chỗ), COM `COM_DOMAIN_*` (9 chỗ).
- Resolver: toàn bộ resolver MES kế thừa (≈45 resolver trong `presentations/mes/resolvers/resolvers.module.ts`) + resolver mới: `SpecificationResolver` (`getSpecificationList`, `saveSpecification`, `deleteSpecification`: `presentations/mes/resolvers/spec/specification.resolver.ts:34,48,62`), `UserWarehouseResolver` (list/detail/save), `BusinessPartnerResolver` (4 query + 4 mutation), `CommonCodeResolver`, `LangResolver`, `UuidResolver`; module logistics (GraphQL cho LGS) vẫn còn (`LogisticResolversModule`).
- **Đặt tên lệch** [ĐX]: spec/warehouse nằm ở `domains/wms/services/...` và class `Wms*Service` nhưng proto namespace là `app.fcom.*` và resolver đặt trong `presentations/mes/resolvers/...`. Ba tầng đặt tên theo 3 hệ khác nhau.
- **R5 (cao, bảo mật) [ĐX]**: `MESPermissionGuard` (`utils/permission/mes-permission.guard.ts:~17-23`) `if (!rule) return true;`; `MESPermissionMap` có 74 entry (`utils/permission/mes-permission-map.ts`) toàn là MES cũ, **không có** `getSpecificationList|saveSpecification|deleteSpecification|getUserWarehouse*|saveUserWarehouse|*BusinessPartner*` (grep rỗng). => Mọi user có JWT hợp lệ gọi được CRUD spec/warehouse/business partner mà không qua RBAC; header `x-menu-url`/`x-button-code` do FE gửi (`saas-sy-fe/src/graphql/menu-context.link.ts`, `button-context.link.ts`) không được kiểm với các resolver này.
- Test: 41 file test (kế thừa), có `test/presentations`, `test/domains`. Không kiểm chạy.
- CI: như service (dev/uat/sy-uat); env commit (`env/.env`, `env/.env.local`). `graphql.schema.gql` (114 KB) tự sinh, không track git. `console.*` 18, TODO 25.

---

## 6. `saas-sy-api` ("SAAS Public API Hub")

- Remote `.../saas-sy-api.git`; 846 commit; 2024-01-29 đến 2026-03-18 (`0689a12 Update ENV`). **Fork của saas-bff** (root `a60ca93`); mục đích sau tách: "API HUB" commit `c8fffe2` 2026-03-08 (Dai Ho): đổi thành cổng REST công khai kèm Swagger cho đối tác/bên ngoài, proxy gRPC sang SY, LGS, COM.
- Stack [ĐX]: như BFF nhưng thêm `cookie-parser`; `@clv-saas-sy/saas-sy-protobuf` **0.1.6** (cũ nhất trong nhóm, lệch với service 0.1.23), Nest Swagger ^7.2. Package name `@factory/saas-bff`, license UNLICENSED.
- Entry `src/main.ts`: Swagger tại `/api-docs` (bảo vệ bằng `createSwaggerAuthMiddleware`), `/api-docs/auth` (chỉ login, public), `/api-docs/v1/MES`, `/api-docs/v1/LGS` (lọc theo tag COM + MES/Logistic), port `PORT||4000`. `tagsSorter` nhắc nhóm `['MRP','MES','WMS','LGS']` (kế thừa ý định hub đa module).
- Tính năng THẬT: 45 REST controller (tất cả có `@ApiTags`): COM (auth login/logout/verify-token/get-users, menu, common-code, code-mgmt), MES (~35 controller kế thừa), Logistic Import (booking, inbound, purchasing, material) và Export (payment, bom-update, material-info, bom-consume, customer-order, booking-co-list, booking-list). **Không có endpoint cho specification/warehouse/business partner** (grep rỗng ở `presentations/rest`). `docs/API-DOCS-COM.md` mô tả `get-users` là POST nhưng code là `@Get('/v1/get-users')` (`auth.controller.ts:~46`), và dẫn đường `saas-public-api/...` (tên repo cũ).
- Auth: `GraphQLAuthGuard` (APP_GUARD, vẫn tên GraphQL dù là REST), `@Public()` cho login; permission `MESPermissionGuard` (cùng fail-open như BFF).
- CI/Deploy: `deployment/.gitlab-ci-dev.yml` (runner `saas-sy-dev`, image `saas/saas-public-api:develop`), `deployment/Dockerfile.dev`; `docker/` (docker-compose, redis scripts). Env commit (`env/.env`, `.env.local`). Có file `Import - Shortcut.lnk` (shortcut Windows) bị commit; README còn nguyên mẫu.
- Test: thư mục `test/` có 80 file `.ts` (gồm fixtures/mock) kế thừa từ bff. [GĐ] chưa chạy.

---

## 7. `saas-sy-fe` (SEOYOUNG frontend)

- Remote `.../saas-sy-fe.git`; **1503 commit**; 2024-01-26 ("Init project FE-MES") đến 2026-04-22 (`6c788924 handle duplicate option name`, Hao Nguyen). Nhánh: develop (HEAD) + 4 feature/SY-*.
- Stack [ĐX] (`package.json`): Next **^16.0.0** + React **^19**, Apollo Client 3.8.8 + experimental-nextjs-app-support, `@clt-saas-ui/saas-common-ui` **0.1.34** (LGS dùng 0.1.38), TanStack Table 8.11, `antd ^6.3.1` (có dùng ở SY, khác LGS) + `@ant-design/charts`, chart.js + react-chartjs-2, flowbite(-react), `@geist-ui/react`, `@heroicons/react`, `xlsx` + `exceljs`, `jsbarcode`, `decimal.js`, `socket.io-client`, i18next 25, zustand 4.4.6, tailwind 3.3.5, jest 29 + msw, eslint 9 + sonarjs. `engines.node >= 20.9.0` nhưng `.nvmrc` v18.16.0 (mâu thuẫn).
- Cấu trúc: `src/app/(dashboard)/...` (95 page), `src/features/<module>/...` (logic), `src/graphql`, `src/shared`, `src/styles/theme.*` (theme/brand). Middleware `src/proxy.ts` chỉ kiểm cookie `hcUserData`.
- **Tính năng THẬT vs placeholder [ĐX]**: 
  - Có code thật: `master-data/business-partner` (11 file, ~7.060 dòng; `BusinessPartnerDetailDrawer.tsx` 2827, `BusinessPartnerRegistrationModal.tsx` 2481, `BusinessPartnerPage.tsx` 686), `warehouse` (+ location tree/panel, 3.698 dòng, `WarehouseFormPage.tsx` 1666), `specification` (2.571 dòng, `SpecificationFormPage.tsx` 1326), `item` (2.064), `location` (1.822), `unit` (1.098), `template-crud` (2.028, mẫu/prompt template để sinh CRUD), `dashboard` (4 màn: manufacturing/quality/sales/shipment, 1.773 dòng, không có `useQuery` -> dữ liệu tĩnh/chart; [GĐ] mock).
  - Có `useQuery/useMutation` thật chỉ ở: business-partner, item, location, specification, unit, warehouse (grep).
  - **77/95 page là placeholder** hiển thị chuỗi như "Sales --> Order Page" (`features/sales/order/OrderPage.tsx`; nhóm claim, cost, cost-accounting, customer, inventory, manufacturing, production, production-operation, purchase, quality, sales, statistic, system, và master-data/{common-code,currency,customer,equipment,material,product,tax-rate}).
- Auth: giống LGS (cookie `token` đọc bằng `document.cookie`, `Authorization: Bearer`), thêm 2 ApolloLink gửi `x-menu-url` và `x-button-code` cho RBAC ở BFF (`graphql/menu-context.link.ts`, `button-context.link.ts`). Không thấy `console.log` token ở SY (`client.ts:26-42`); `console.*` tổng 11 chỗ.
- Trace Specification (khớp với doc `my_doc/SEOYOUNG/wiki-specification-*.md`, số dòng trong doc ĐÃ LỆCH sau commit 2026-04-20..22):
  1. `SpecificationPage.tsx:230 handleRowDoubleClick` -> `router.push('/master-data/specification/<specCode>')`; truyền `onRowDoubleClick` ở dòng 377 (doc ghi 202-204/352).
  2. `SpecificationFormPage.tsx` (1326 dòng): `useQuery(GetSpecificationListDocument)` dòng 245-248 với `companyCode: resolveCoCdForSpecificationApi()` (= `UserHelper.getCoCd()`, `specificationApi.ts:82`); `useMutation(SaveSpecification/DeleteSpecification)` dòng 343-344; `validate` là `async useCallback` ở dòng 929 (doc mô tả bản sync cũ ở dòng 329); các thay đổi mới: spec type = field, kiểm tên option trùng.
  3. BFF `specification.resolver.ts:34-45` -> `WmsSpecificationService.getSpecificationListDirect` (`domains/wms/services/spec/domain.wms.service.specification.service.ts:28`, normalise `companyCode` upper-case) -> gRPC `127.0.0.1:54001` (`wms-specification.grpc.setup.ts:7-10`).
  4. Service `SpecificationController` (`domain.specification.controller.ts:19-31`) -> `SpecificationService` (`domain.specification.service.ts`) -> `SpecificationRepository.getSpecificationList` (`specification.repository.ts:64-115`; filter đã đổi: `specCode` ILIKE keyword OR `specName` ILIKE, thêm `specificationId`, `specType`, `useFlag`; doc ghi bản cũ `ILIKE` chỉ cột). DB `mdm_spec` + `mdm_spec_opt` (tenant DB).
  5. Save: `saveSpecification` (`domain.specification.service.ts:47-61`): validate code/mode/user, tạo mới (kiểm trùng code -> `alreadyExists`) hoặc cập nhật + xoá/upsert option, audit `cre_usr_id`/`upd_usr_id` lấy từ JWT context; delete là soft-delete (`useFlag='N'`, dòng 188-216). Lỗi i18n qua `grpcI18n` với key `seoyoung.specification.toast.*`.
- Trace Warehouse/Business Partner tương tự (FE `WarehousePage/FormPage`, `BusinessPartnerPage` -> resolver `userwarehouse/businesspartner` -> `app.fcom.user_warehouse|business_partner` -> `UserWarehouseService`/`BusinessPartnerDomainService` -> `mdm_whs*`, `mdm_bp*`). [ĐX] tầng BFF/service; FE đọc ở mức file danh sách và kích thước, không đọc từng dòng.
- Test: `__test__/` (3 file test), không thấy test cho specification/warehouse/business-partner. CI: dev/uat/sy-uat (cùng mô hình). `env/.env.development`, `.env.local` commit.
- Chất lượng: component khổng lồ (2827, 2481, 1666, 1326 dòng) trộn UI + GraphQL inline (`SaveSpecificationDocument = gql...` ở `SpecificationFormPage.tsx:80`, không đi qua codegen `client.graphql`); `template-crud/PROMPT-TEMPLATE.md` cho thấy một phần code sinh bằng LLM theo template.

---

## 8. `saas-sy-protobuf`

- Remote `.../saas-sy-protobuf.git`; 800 commit; 2024-01-29 đến 2026-04-13 (`0a7a6356 Version Packages`, Dai Ho). Fork của `saas-protobuf`.
- Cấu trúc [ĐX]: `src/app/{base,fcom,logistics,mes,mrp,payment}`; `buf.gen.yaml` dùng plugin `stephenh-ts-proto:v1.163.0` (nestJs=true, addGrpcMetadata, outputIndex, useDate) + `pseudomuto-doc` (PROTO.md); `java/` (Gradle) sinh Java cho MRP backend; quản lý version bằng **Changesets** (`.changeset`, `CHANGELOG.md`), publish lên npm registry GitLab project 1195 (`publishConfig`).
- `fcom` thực có: `business_partner` (base + service: **4 rpc**), `specification` (service, **3 rpc**), `user_warehouse` (service, **2 rpc**).
- **Lệch phiên bản [ĐX]**: `package.json` version **0.1.12** (CHANGELOG đầu 0.1.12) trong khi service dùng **0.1.23**, bff 0.1.21, api 0.1.6. Checkout cục bộ không chứa `app/fcom/common` (đang được service/BFF dùng: `helpers/setup.ts` 'app.fcom.common.service.v1') và `business_partner` chỉ 4 rpc trong khi `BusinessPartnerController` triển khai 7 phương thức => **clone local của protobuf chậm hơn bản đã publish** (hoặc bản 0.1.13-0.1.23 build từ nhánh chưa fetch). Cần `git fetch` để xác nhận (tôi không chạy vì chỉ-đọc).
- 12 file `clv-saas-sy-saas-sy-protobuf-0.1.0.tgz ... 0.1.11.tgz` **được commit vào git** (artefact nhị phân, `git ls-files | grep tgz` = 12). Không có `saga`/`integration`/`wms` như `saas-protobuf` (LGS saga proto chỉ ở saas-protobuf).
- Test: `test/jest.json` (có thư mục test). CI: `.gitlab-ci.yml`. 

---

## 9. Điểm thiếu thông tin / câu hỏi mở
1. SEOYOUNG là khách hàng nào, ngành gì, mô hình triển khai (dedicated hay chung hạ tầng SaaS)? Repo không nêu. Môi trường "sy-uat" có runner riêng (`saas-sy-sy-uat`).
2. DDL (`mdm_*`) do đâu quản lý (COM backend? DBA)? Cả LGS lẫn SY đều không có migration cho bảng chính.
3. `EntityManager` global trong 3 service LGS có thực sự ghi sai DB không? (cần chạy hoặc đối chiếu DB `DB_NAME`).
4. SY service -> LGS: có đang chạy ở UAT không (thiếu auth metadata)?
5. Checkout `saas-sy-protobuf` có cần `git fetch` để lấy 0.1.13-0.1.23? 
6. LGS `docs`/README không mô tả nghiệp vụ; luồng Import PO (PO từ MRP -> `lgs_imp`) do ai gọi `createPurchasingOrder`: có saga `saga-integration/purchasing-order` (đã thấy ở LGS), chưa trace đầy đủ phía MRP.
7. Chưa đọc từng dòng các repository SQL của LGS (79 raw query) và 2827 dòng BusinessPartnerDetailDrawer; chưa chạy test/lint/build.
8. Trạng thái nhánh đang checkout: sy-bff và sy-service đang ở `feature/SY-spec-config-information` (không phải develop) nên phản ánh code feature chưa chắc đã merge.
