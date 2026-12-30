# Technical audit — mảng MRP (saas-mrp-fe / saas-mrp-bff / saas-mrp-service / WMS\mrp)

Ngày audit: 2026-11-28 (theo ngày hệ thống; commit mới nhất trong 4 repo là 2026-05-27). Chỉ đọc, không sửa source.
Quy ước: **[ĐX]** = đã xác minh bằng file:dòng / lệnh; **[GĐ]** = giả định/suy luận, cần xác nhận.
Đường dẫn tính từ `d:\HoangHao\CLV\SAAS_Internal\`. Không có `node_modules` trong 3 repo mới (không build/chạy được thử) -> phiên bản lấy từ `package.json` + `yarn.lock`.
Lưu ý quyền: một lệnh đọc giá trị secret trong `application*.properties` (WMS\mrp) bị hệ thống từ chối; tôi chỉ kiểm tra "literal hay placeholder" (không in giá trị).

---
## 0. Tóm tắt các phát hiện quan trọng nhất

1. **Lịch sử git gây hiểu nhầm**: `saas-mrp-service` và `saas-mrp-fe` có CÙNG root commit `7d29e744` (2021-04-26, "CHI DOAN Init project") với `WMS/mrp`; tức 2 repo này được tạo bằng cách fork toàn bộ lịch sử repo Java legacy rồi thay source. Code NestJS/Next.js thật chỉ bắt đầu từ **2026-03-01** (commit "SaaS-0: Separate MRP to FE --> BFF --> BE") và **2026-04-22** ("New MRP", +95.859/−111.742 dòng, 2731 file) [ĐX: `git -C <repo> rev-list --max-parents=0 HEAD`, `git show --stat 13697d7da`]. `saas-mrp-bff` có lịch sử riêng (từ 2024-01-29, là BFF dùng chung MES/LGS/COM, nhánh MRP thêm từ 2026-03-01).
2. **`saas-mrp-service` từng là Java Spring Boot gRPC (909 file .java ở commit `7ac107ad8`, tháng 3/2026) rồi bị viết lại hoàn toàn thành NestJS ngày 2026-04-22.** Hiện 0 file .java ở HEAD [ĐX]. => `my_doc\code_review_mrp_service.md` mô tả bản Java đã bị thay thế (Java 8/Spring Boot 2.4.1, MyBatis, gRPC port 51054, JWT secret hardcode...) -> **lỗi thời, không áp dụng cho code hiện tại**. `my_doc\mrp-bff_code_review_report.md` cũng nhắc Redis/WebSocket nhưng code BFF không dùng (xem §3.8).
3. Stack mới ĐANG chạy trên nhánh `feature/SAAS-sync-data-WMS-to-MES` (cả 3 repo; ahead develop: FE 2, service 3, BFF 0 commit). Hoạt động mạnh: 2026-03: ~81-88 commit/repo, 2026-05: ~41-61.
4. **Phạm vi phủ**: FE 70 trang `page.tsx` (+1 dashboard placeholder); 202 operation GraphQL trong `client.graphql`, **100% root field tồn tại trong BFF** [ĐX]; service implement 303/342 rpc proto MRP (phần thiếu phần lớn là ADM chuyển sang COM). Chỉ 2 rpc thật sự thiếu trong service mà BFF/FE đang gọi: `ExportExcelBOM`, `ExportTemplateImportCo` (xem §6.2).
5. **Không có test thật cho MRP** (FE 0, service 0, BFF 39 file test nhưng toàn bộ là MES/Logistics) và **CI chỉ build+deploy Docker, không chạy lint/test/tsc** (§10). FE `next.config.mjs:9` bật `typescript.ignoreBuildErrors: true`.
6. **Không có migration/DDL trong repo** (`migration:run` trỏ vào thư mục không tồn tại). DB per-tenant `saas_<coCd>` + schema `<coCd>`; entity chỉ là "column map" (không FK/index/relation) (§7).
7. **Rủi ro bảo mật/authZ**: MRP không có RBAC phía server (không op MRP nào nằm trong `MESPermissionMap`); chỉ FE ẩn/hiện nút bằng `usePageAuth` (§8).
8. **Không tương đương 100% nghiệp vụ legacy**: ví dụ `updateAccOutBound` bản mới bỏ ghi `mrp_invt_ded_his`/`mrp_invt_his`, nhánh "move available from dedicate", tính `ADV_QTY`, và không gọi MES (§12.4).

---
## 1. Bối cảnh & dòng thời gian (git)

| Repo | Remote | Nhánh hiện tại | #commit | Commit đầu | Commit cuối | Ghi chú |
|---|---|---|---|---|---|---|
| saas-mrp-fe | gitlab.cyberlogitec.com.vn/clv-factory/saas/saas-mrp-fe | feature/SAAS-sync-data-WMS-to-MES | 2551 | 2021-04-26 | 2026-05-27 | package.json Next.js thêm 2026-03-01 (`f41892f7`); `New MRP`/`New MRP FE` 2026-04-22/05-02 |
| saas-mrp-bff | .../saas/saas-mrp-bff | feature/SAAS-sync-data-WMS-to-MES (= develop) | 988 | 2024-01-29 | 2026-05-26 | 2024: 562, 2025: 266, 2026: 160 commit; mrp usecases thêm `17fe78e` 2026-03-01 + `752eb18` 2026-04-22 |
| saas-mrp-service | .../saas/saas-mrp | feature/SAAS-sync-data-WMS-to-MES | 2467 | 2021-04-26 | 2026-05-26 | NestJS: `13697d7da` 2026-04-22 "New MRP". Working tree: `M env/.env.local` |
| WMS/mrp (legacy) | clv-dev/factory/wms/mrp | mrp-pre-dev | 3818 | 2021-04-26 | 2025-11-12 | 152 nhánh remote; nhánh mới nhất `production-sambu` 2025-11-14; working tree: `M .../POPlanningService.java` (chưa commit) |

- Nhánh remote đáng chú ý (FE/service/BFF): `develop`, `develop-old`, `develop_bk_2026_03_01` (backup trước tách), `uat`, `production` (FE/BFF), `sync-DR-MRP-to-WMS` (BFF), `feat/Inventory-In-Out-History`, `feature/BUG_54_PO-planning-available-on-way`, `feat/SAAS/fix-po-dedicated|fix-po-list|fix-co-list|fix-round-cons` (service).
- Đóng góp trong giai đoạn stack mới (từ 2025-12-01, theo `git shortlog`): service — Dai Ho 58, Huy Nguyen 22, Bao Phan 20, Nam Nguyen 18, duy.ngo 14, Thanh Nguyen 11...; FE — Dai Ho 33, Huy Nguyen 22, Nam Nguyen 21, duy.ngo 18, Bao Phan 17, Hoang Hao Nguyen 12...; BFF — Dai Ho 61, thytrancyberlogitec 20, Bao Phan 18...
- Kiến trúc đích (ghi trong commit "Separate MRP to FE --> BFF --> BE"): FE (Next.js) -> BFF (NestJS GraphQL) -> Service (NestJS gRPC) -> PostgreSQL. `.cursor\rules\saas-monorepo-boundaries.mdc` quy định: FE chỉ UI, BFF chỉ aggregation/shape, service chứa domain logic.
- Stack Webix cũ (`saas-mrp-fe-webix`) KHÔNG nằm trong workspace; tham chiếu `design.md/proposal.md/tasks.md` nói về nó. Webix FE legacy thật nằm trong `WMS/mrp/front-end` (Webix 7.0.0).

---
## 2. saas-mrp-fe (Next.js)

### 2.1 Mục đích nghiệp vụ MRP (suy từ route/page code)
MRP = lập kế hoạch nguyên vật liệu cho sản xuất may mặc/SKU (khách hàng Sambu/Xoilac... theo comment & my_doc): từ Customer Order (CO) + BOM sản phẩm -> tính tổng tiêu hao (CO Calculation) -> lập/duyệt Purchase Order (PO Creation/Planning/Purchasing) -> nhận hàng (Stock Receiving/Inbound) -> tồn kho & "dedicate" vật tư cho CO (Inventory/Dedicate) -> giao hàng (Delivery Request/Work Order/Outbound) -> báo cáo/monitoring/audit. Người dùng: nhân viên mua hàng/kế hoạch/kho/quản trị của công ty tenant. [GĐ về mô tả tổng quan; từng page ở §6 là ĐX theo code.]

### 2.2 Tech stack (package.json + yarn.lock)
| Hạng mục | Phiên bản (lock) | Dùng thật? |
|---|---|---|
| Next.js App Router, Turbopack dev (`next dev --turbopack -p 3004`) | next 16.2.6 | ĐX `package.json:6`; file `src/proxy.ts` (tên middleware mới của Next 16) |
| React | 19.2.6 | ĐX |
| Apollo Client + `@apollo/experimental-nextjs-app-support` | @apollo/client 3.14.1 | ĐX `src/graphql/client.ts` |
| GraphQL Codegen (typed-document-node, near-operation-file) | @graphql-codegen/cli ^5 | ĐX `codegen.setup.ts`; generated: `client.generated.ts` 18.142 dòng, `types.generated.ts` 13.433 dòng |
| UI | `@clt-saas-ui/saas-common-ui` 0.1.38 (112 file import) + antd 6.4.2 (10 file) + Tailwind 3.4 | ĐX grep. `flowbite`, `flowbite-react`, `xlsx`, `lodash` khai báo nhưng **0 file import** |
| State | zustand 4.5 (`useMenuStore`, `useToastStore`, `useAuthStore`) | ĐX; `useAuthStore` là tàn dư ("kept for backward compatibility") |
| i18n | i18next 25 + react-i18next 16 + http-backend; 3 ngôn ngữ `en/ko/vi` (`public/locales/*/{labels,msg}.json`) | ĐX `src/i18n/i18n.ts` |
| Excel | exceljs 4.4 (7 file; hook `useExcelExport`) + file-saver; phần lớn export do BFF/service trả base64 | ĐX |
| Table | `MrpTable` (src/components/common) bọc antd Table, **phân trang client-side** | ĐX `MrpTable.tsx:104` |
| Lint/format | ESLint 9 flat config, Prettier 3, Husky 8 | ĐX |
| Test | **không có** (không jest/vitest, 0 file test) | ĐX |
| TypeScript | `strict: true` (`tsconfig.json:11`) nhưng `ignoreBuildErrors: true` | ĐX |

### 2.3 Cấu trúc & entry
- `src/app/layout.tsx` (root), `src/app/(dashboard)/layout.tsx` (Sidebar + Header + Toast), trang con theo domain: `admin(7) consumption(5) contract(7) customer-order(6) delivery(4) management(5) monitoring(19) product-bom(2) purchasing(6) system(1)` + legacy `stock(8)`, `report(1)` + `page.tsx` dashboard (chỉ tiêu đề tĩnh, `(dashboard)/page.tsx:1-14` => placeholder).
- `src/graphql/` (client, apollo-wrapper, error.link, remove-typename.link, `client.graphql` 2033 dòng gồm 202 operation, `queries/*` wrapper), `src/components/common` (MrpTable, SearchBar, PageModal, pickers/*), `src/hooks` (`usePageAuth`, `useMessage`, `useCodeList`, `useExcelExport`...), `src/lib` (`rest-client.ts`, `user-helper.ts`), `src/stores`.
- Mẫu mỗi trang: `page.tsx` + (thường) `useService.ts` + `*Modal.tsx` (đúng `.cursor/rules/design.md`). 34/70 thư mục trang có `useService.ts`; còn lại gọi Apollo ngay trong page.tsx.
- `scripts/*.js` (convert-rest-to-graphql, migrate-antd-to-clv, ...) = công cụ codemod một lần dùng khi port, không phải runtime.
- `postinstall` (package.json) **copy `../saas-mes-fe/node_modules/@clt-saas-ui`** vào node_modules -> phụ thuộc repo anh em phải cài trước [ĐX], dễ vỡ.

### 2.4 Auth/tenant ở FE
- Token từ cookie `token` (đọc `document.cookie`, không HttpOnly) gắn `Authorization: Bearer` (`src/graphql/client.ts:27-41`); `credentials: 'include'`, header `apollo-require-preflight` (CSRF của Apollo).
- `src/proxy.ts:4-10`: chỉ kiểm tra **sự tồn tại** cookie `hcUserData`, không verify -> redirect về `NEXT_PUBLIC_PORTAL_URL`. Login nằm ở portal (repo khác).
- `coCd` hiển thị lấy từ cookie `hcUserData` (`src/lib/user-helper.ts`). Server không tin giá trị FE (xem §8).
- `usePageAuth(pageCode)` gọi `getUserMenuButtons(mnuId)` để lấy danh sách nút được phép (UI-level) (`src/hooks/usePageAuth.ts`). Menu sidebar từ `getMenuByRole(module: DEFAULT_SITE_MODULE)` (`components/layout/Sidebar.tsx:47`), `href = '/' + item.url` -> **URL trang phụ thuộc dữ liệu menu trong COM** [GĐ: không xem được DB].
- `errorLink` redirect `/unauthorized` khi `FORBIDDEN` — **route `/unauthorized` không tồn tại trong `src/app`** [ĐX] (sẽ 404).

### 2.5 Code chết / không nhất quán ở FE [ĐX]
- `src/hooks/useMrpApi.ts` (bridge `mrpQuery/mrpMutation` GraphQL) — **không file nào import**, và BFF **không có** op `mrpQuery/mrpMutation` (grep schema/ src rỗng).
- `src/app/(dashboard)/stock/*` (8 trang) và `report/MGT_RPT_03`: pattern cũ (`r.success`, `QueriesX.query.y`), trùng chức năng với `contract/STK-REC-01`, `monitoring/STK-INV-02`... Ví dụ `stock/STK_REC_01/page.tsx:98` gọi REST `'/rest/api/inbound/exportExcel'` — **BFF không có controller này** (`MRPControllersModule` chỉ có `ApiMonitorController`; `grep "api/inbound" saas-mrp-bff/src` chỉ thấy trong .md).
- `next.config.mjs:12-48` `rewrites()` map `/MGT-ORD-01 -> /mgt/MGT_ORD_01`, `/STK-REC-01 -> /stock/STK_REC_01`...: thư mục `mgt/` **không tồn tại**; rewrite `STK-*` trỏ vào trang legacy `stock/*` thay vì trang mới `contract/*|monitoring/*`. Khả năng cao là cấu hình stale từ đợt port đầu [GĐ về tác động runtime; tồn tại cấu hình là ĐX].
- `src/utils/upload.ts:60` upload ảnh bằng **REST** `rest/api/common/uploadSingleFile`, trong khi BFF chỉ cung cấp **GraphQL mutation** `uploadSingleFile` (`saas-mrp-bff/.../mgt/common/common.resolver.ts:100`) và không có `@Post` REST nào cho path này [ĐX grep] => upload ảnh sản phẩm (NewProdModal, ImageUploadBox) nhiều khả năng lỗi 404 [GĐ: chưa chạy thử].
- 47 chỗ `any`, 5 `console.*`, 7 `TODO(backend)` (liệt kê §6.3).

---
## 3. saas-mrp-bff (NestJS GraphQL)

### 3.1 Vai trò
BFF GraphQL cho FE MRP; gRPC xuống `saas-mrp-service` (MRP), COM (user/menu/company/code/upload/saga), và các service tích hợp MES/LGS/WMS. Thực chất là **BFF "gộp" MES + Logistics + COM + MRP** (không chỉ MRP): `app.module.ts:7-35` import đồng thời `presentations/mes`, `presentations/logistics`, `domains/mes`, `domains/logistics`.

### 3.2 Tech stack
| | Phiên bản | Dùng thật? |
|---|---|---|
| NestJS common/core | 10.4.22 (lock) | ĐX |
| GraphQL code-first | @nestjs/graphql 12, @nestjs/apollo 12, @apollo/server 4.13.0, schema auto `graphql.schema.gql` (file này **bị .gitignore** `.gitignore:37`, sinh runtime) | ĐX `infrastructure/graphql/graphql.module.ts` |
| gRPC | @nestjs/microservices 10.3, peer `@grpc/grpc-js 1.10.4`; proto từ `@clv-factory-saas/saas-protobuf 0.1.77` + `@clv-factory-com/factory-com-protobuf 0.8.72` | ĐX |
| Auth | jsonwebtoken, RS256 (public key `JWT_PUBLIC_KEY`) | ĐX `auth/jwt-auth.service.ts:16` |
| DataLoader | dataloader 2.2 (`infrastructure/dataloaders/*`: admin-user, bom-details, category, common-code, country, similar/supplier-by-material) | ĐX |
| Test | jest 29 + ts-jest/swc (39 file `*.test.ts`, chỉ mes/logistics) | ĐX |
| **Không dùng** dù có dependency | TypeORM/pg (module `infrastructure/postgresql/repositories.module.ts` không được import ở đâu, entity mẫu post/user/role/pdahist = code template), `ioredis`, `socket.io`, `@nestjs/websockets`, `@faker-js/faker` | ĐX grep (0 usage ngoài file template) |
| TS | `strictNullChecks:false`, `noImplicitAny:false` (`tsconfig.json:16-18`); ESLint tắt `no-explicit-any` | ĐX |

### 3.3 Cấu trúc (MRP-only: domains/mrp 14.439 dòng, presentations/mrp 21.081 dòng)
- `src/main.ts`: `setGlobalPrefix('rest')`, cookie-parser, body 50MB, CORS theo `CORS_ALLOWED_ORIGINS`, ValidationPipe, `GraphQLContextInterceptor`, `ResponseInterceptor`; cổng `PORT||9094`.
- `src/presentations/mrp/resolvers/{com,common,company,menu,mgt,stk,public,ui-report}/**` — **106 resolver**, **164 `@Query` + 123 `@Mutation`** (grep `@Query(`/`@Mutation(` trong presentations/mrp) [ĐX]. Mỗi nghiệp vụ gồm `*.resolver.ts` + `*.recipe.ts` (GraphQL type/input) (+ `*.field.resolver.ts` dùng DataLoader).
- `src/domains/mrp/{usecases,services,grpc}` — usecase = client gRPC bọc (extends `BaseGrpcUsecase`), service = interface mỏng; `grpc/mrp.grpc.setup.ts` đăng ký ~90 proto (`app/mrp/**`) vào `MRP_GRPC_CLIENT`, url `MRP_GRPC_ENDPOINT` (mặc định `localhost:50054`, `infrastructure/configuration/index.ts`).
- `src/domains/{wms,lgs,mes}-integration` + `src/common/{saga,api-log}`: gọi WMS/LGS/MES qua gRPC (xem §9).
- `src/domains/mrp/route-function-matrix.md`: tài liệu chuyển đổi route REST -> entity (còn nhắc `fallback` "deprecated compatibility bridge"; không thấy code fallback tương ứng).
- Điểm lạ: `presentations/mrp/controllers/mrp.controllers.module.ts` import `ApiMonitorController` từ thư mục `presentations/com` (kiểu cross-import).

### 3.4 Auth/AuthZ (BFF)
- 3 global guard (`app.module.ts:62-73`): `GraphQLAuthGuard` (JWT Bearer RS256 -> `req.user`, `req.accessToken`), `HttpAuthGuard`, `MESPermissionGuard`. Mỗi resolver MRP còn `@UseGuards(GraphQLAuthGuard)` thừa.
- `@CurrentUser()` trả `{usrId, usrNm, usrCoCd}` từ JWT; resolver ghi đè `coCd: user.usrCoCd` (ví dụ `cust-order.resolver.ts:~76-80`).
- `GraphQLContextInterceptor` lưu token vào AsyncLocalStorage (`infrastructure/context/request-context.ts`); `auto-metadata-grpc-client.factory.ts` tự gắn `authorization: Bearer <JWT người dùng>` (+ `x-service-token` = `INTERNAL_SERVICE_TOKEN`) vào MỌI lời gọi gRPC. **AppModule.onModuleInit monkey-patch `ClientGrpc.prototype.getService`** (`app.module.ts:80-115`) — kỹ thuật dễ vỡ khi nâng Nest.
- **Hạn chế RBAC (ĐX)**: `MESPermissionMap` (`utils/permission/mes-permission-map.ts`, 74 key) **giao với 287 op MRP = ∅** (script đối chiếu). Tức `MESPermissionGuard` không áp dụng cho bất kỳ op MRP nào (rule không tìm thấy => `return true`, `mes-permission.guard.ts:~27`). MRP chỉ có xác thực + tenant, không kiểm tra quyền nút/menu phía server.

### 3.5 Giao tiếp
Xem §9. GraphQL: `csrfPrevention` bật (`graphql.module.ts`), `introspection` tắt ở production, `cors: origin:true` ở cấp Apollo (trùng với `enableCors` ở main.ts — hai lớp CORS cấu hình khác nhau).

### 3.6 Logic nghiệp vụ nằm trong BFF (trái rule biên giới) [ĐX]
- `cust-order.resolver.ts` (504 dòng): build payload MES, đồng bộ MES `CreateCustomerOrderDetail/DeleteCustomerOrderDetail`, saga `CO_UPDATE_STATUS` (steps `MRP_UPDATE_STATUS`, `LGS_PUSH_CO` — dòng ~261, ~290; MES sync chỉ "fire-and-log" sau saga khi APPROVED, dòng ~337-360, không compensate).
- `purchasing.resolver.ts` (saga `PO_SAVE`, step `LGS_PUSH_PO` dòng 383/413), `order-qty-popup.resolver.ts` (`PO_UPDATE_QTY`), `adjust-dedicate-popup.resolver.ts` (`PO_ADJUST_DEDICATE`, step `LGS_UPDATE_PO`), `delivery-request.resolver.ts:186-265` (sync WMS).
- `SagaRunner` (`common/saga/saga.runner.ts:49`) lưu trạng thái qua gRPC `CommonSagaService` của COM (`saga-state.client.ts`), có heartbeat 5s. `saga.recovery.ts:16` ghi rõ "First cut: only logs the recoverable batch" — **recovery chưa thực sự chạy lại saga**. Comment đầu `saga.runner.ts` ghi "com_saga in MRP DB" còn `saga-state.client.ts` ghi "COM DB" -> tài liệu nội bộ mâu thuẫn.

### 3.7 Test
`test/` = 92 file (39 `*.test.ts`) chỉ cho `presentations/mes`, `domains/{mes,logistics}`; **0 test MRP** [ĐX `find test -name '*.test.ts'`].

### 3.8 Dead code / duplication
- Dependency & code template không dùng: TypeORM module, ioredis, socket.io, faker (xem bảng).
- Toàn bộ nhánh MES (`domains/mes` 181 file, `presentations/mes` 87 file; 54 Q + 67 M) và Logistics (66+25 file; 34 Q) bị nhân bản trong BFF MRP — là bản sao của BFF/stack khác (`saas-bff`, `saas-mes-*`) [GĐ: nguồn gốc; ĐX: tồn tại & được import ở `app.module.ts`].
- `schema.gql` cục bộ (sinh ra) chứa cả op MES/LGS (vd. `createBooking`, `saveBomConsume`...) nên FE codegen thấy schema rộng hơn nhu cầu MRP.

---
## 4. saas-mrp-service (NestJS gRPC)

### 4.1 Tech stack
| | Phiên bản |
|---|---|
| NestJS 10.4.22; `@nestjs/microservices` 10.3 (Transport.GRPC); `@grpc/grpc-js` 1.14.3 | ĐX lock |
| TypeORM 0.3.30 + `pg` 8.21.0 (PostgreSQL) | ĐX |
| `@nestjs/jwt` 11 (verify RS256), `@nestjs/schedule` 4 (`ScheduleModule.forRoot()` nhưng grep `@Cron|@Interval|@Timeout` trong service = 0 => chưa có job), `lru-cache` 7.18 | ĐX package.json |
| exceljs 4.4.0 (`utils/excel-export.ts`: `buildExcel`, `buildExcelAuto`, 51 call-site) | ĐX |
| Proto: `@clv-factory-saas/saas-protobuf 0.1.77` (nguồn `saas-protobuf/src/app/mrp/**`, 96 service, 342 rpc) | ĐX |
| TS lỏng: `strictNullChecks:false`, `noImplicitAny:false`; 738 chỗ `any` trong `domains` | ĐX |
| ESLint 10 + sonarjs plugin, Prettier; Husky pre-commit chạy lint:fix/format/lint/build | ĐX |

### 4.2 Cấu trúc
- `src/main.ts`: `createMicroservice` gRPC (`helpers/setup.ts`: url `0.0.0.0:${PORT||50056}`, ~96 package & protoPath, loader `defaults:true, longs:Number`), global `GrpcJwtGuard`, `UserContextInterceptor`, `GrpcResponseInterceptor` (tự bọc `{items}` / `{result}`), ValidationPipe.
- `src/domains/{adm,common,connectServices,feature-public,integration,mgt,public-apis,report,root-services,stk,ui-report,wms}` — mỗi nghiệp vụ: `*.controller.ts` (`@GrpcMethod`) -> `*.service.ts` (chuyển tiếp 1-1) -> `*.repository.ts` (SQL/QueryBuilder). 89 controller, 312 `@GrpcMethod`, 95 repository, 388 file, 22.598 dòng trong `domains`.
- `src/entities/*` (44 entity TypeORM), `src/infrastructure/{tenant,guards,interceptors,decorators,grpc,configuration,postgresql}`, `src/utils/{user-context,excel-export,...}`.
- Controllers nhận `request: any` và trả `any` (không dùng type sinh từ proto) — mất lợi ích typed proto.

### 4.3 Truy cập dữ liệu (thống kê grep trong `domains`) [ĐX]
| Kỹ thuật | Số lượng |
|---|---|
| raw `.query(` (SQL thuần, thường `$1..$n`) | 200 |
| `createQueryBuilder` | 189 |
| `getRepository`/`@InjectRepository` (chủ yếu `tx.getRepository(X).save/create`) | 23 |
| `manager.find/findOne/save...` trực tiếp | 0 |
=> ~99% là SQL tường minh/QueryBuilder; entity chỉ làm bản đồ cột. Tham số hoá tốt: không thấy nội suy chuỗi từ input người dùng vào SQL (chỉ `SET search_path TO ${tenantCoCd}` — đã qua regex `^[a-z0-9_]+$`, `user-context.interceptor.ts:78,~167`). Wildcard LIKE từ input không escape (`%${filter.x}%` nhưng vẫn bind param).
- Không có phân trang server-side: `LIMIT`/`OFFSET` chỉ dùng `limit(1)`; list trả toàn bộ (vd. `CustOrderRepository.search` `cust-order.repository.ts:83-185` không limit) [ĐX grep 21 kết quả, hầu hết `LIMIT 1`].
- Vòng lặp query theo từng dòng: `delivery-request.repository.ts:236-290` (validate) và `:309-345` (update) chạy 1-4 query cho mỗi item (N+1 theo item), dù file có bản bulk (`bulkUpdateDeWoRows`, `bulkApplyWzInventoryBkg`).

### 4.4 Multi-tenant (xem §8): database-per-tenant.

### 4.5 Stub / code chết [ĐX]
- `domains/report/services/*` (10 class) chỉ `loadTemplate('xxx.xlsx')` rồi trả buffer; **không có file .xlsx nào** và **không ai gọi** (`grep` ngoài module) -> dead stub.
- `public-apis/mes/mes-api.repository.ts` và `public-apis/logistic/logistic-api.repository.ts`: trả message "requires HTTP client setup" — stub; `country-public.repository.ts` trả `{items: []}` (đã chuyển sang COM); `manage-generate-key.selectAndUpdateMaterialSequence` trả `{items: []}` (`generate-key.repository.ts:~30`).
- `cust-order.repository.ts:821` comment "Export stubs — out of scope" cho `exportExcelCODt` (thực tế có sinh Excel qua ExcelJS).
- `invt-ded-dtl.repository.ts:21`: `TODO(legacy): legacy raw SQL CO-calculation kept inline; not migrated yet.`
- `package.json` script `migration:run` -> `src/infrastructure/postgresql/datasource/app-datasource.ts:5-6` trỏ `__dirname/../entities` & `../migrations` **không tồn tại** (entities ở `src/entities`, không có thư mục migrations).
- Dockerfile `HEALTHCHECK wget http://localhost:${PORT}` trên cổng gRPC (HTTP/2) có thể luôn fail [GĐ].

---
## 5. Luồng đầu-cuối (trace 4 tính năng, FE -> BFF -> gRPC -> service -> SQL)

### 5.1 Tìm kiếm Customer Order (MGT-ORD-02, `custOrdSearch`)
1. FE: `saas-mrp-fe/src/app/(dashboard)/customer-order/MGT-ORD-02/useService.ts:57` `client.query({query: CustOrdSearchDocument})` (op ở `src/graphql/client.graphql:880`).
2. BFF resolver: `saas-mrp-bff/src/presentations/mrp/resolvers/mgt/cust-order/cust-order.resolver.ts:92-103` `custOrdSearch` -> `usecase.search({...input, coCd: user.usrCoCd})`.
3. Usecase gRPC: `saas-mrp-bff/src/domains/mrp/usecases/mgt/cust-order/domain.mrp.usecase.mgt.cust-order.service.ts:83-89` `client.search(req)` (client lấy từ `MRP_GRPC_CLIENT`, constructor dòng 76-79).
4. Service: `saas-mrp-service/src/domains/mgt/cust-order/cust-order.controller.ts:10-13` `@GrpcMethod('CustOrderService','Search')` -> `cust-order.service.ts:8` -> `cust-order.repository.ts:83` QueryBuilder trên `mrp_cust_ord` LEFT JOIN `mrp_cust`, `mrp_cust_ord_dtl`, `UPPER(co_cd)=UPPER(:coCd)`, `GROUP BY` toàn cột; `coCd = getCurrentCoCd()` từ JWT.
- Khác legacy (`WMS/mrp/.../mappers/mgt/CustOrderMapper.xml:27-56`): legacy INNER JOIN `ADM_COM_CD` để lấy tên trạng thái (`stsNm`) và `round(SUM(ttl_amt),2)`; bản mới `statusName = ord.sts_cd` (mã thô) và `SUM(qty_no*ut_price)` [ĐX].

### 5.2 Lưu Customer Order + đồng bộ MES / đổi trạng thái + LGS (MGT-ORD-01)
FE `customer-order/MGT-ORD-01/useService.ts:154,171` (`SaveCustOrdDocument`, `CustOrdUpdateStatusDocument`) -> BFF `cust-order.resolver.ts:104` `saveCustOrd` (gọi `doPostSaveCustOrd` rồi `mesCoDetail.createCustomerOrderDetail/deleteCustomerOrderDetail` bọc `apiLog.fireAndLog`) và `:239` `custOrdUpdateStatus` (saga) -> gRPC `CustOrderService.DoPostSaveCustOrd/UpdateStatus` -> `cust-order.controller.ts:20,40` -> `cust-order.repository.ts:288` (`doPostSaveCustOrd`, transaction, kiểm tra `mode==='1'` = insert) / `:521` (`updateStatus` với các gate `gateDuplicateBomPrice`, `gateProdStsForCoLines`, `gateOrdQtyVsShip`, `hasActiveWarehouse`, `insertDedDtlOnMrpApproved` ghi `mrp_invt_ded_dtl`).

### 5.3 Purchasing / PO (MGT-PUR-01, `purchasingSaveDataPurchasing`)
FE `purchasing/MGT-PUR-01/useService.ts:105` -> BFF `purchasing/purchasing.resolver.ts:313` (lưu MRP trước rồi saga `PO_SAVE` step `LGS_PUSH_PO` ở :383/:413) -> gRPC `PurchasingService.SaveDataPurchasing` -> `purchasing.controller.ts:19` -> `purchasing.repository.ts:204` (`getManager().transaction`). Duyệt PO: `confirmPur` `:403` + tính `updateStockPlan` `:473` (prefetch tồn/dedicate, `flushStockPlanAcc` `:783`).

### 5.4 Delivery Request (STK-OUT-03) + WMS
FE `delivery/STK-OUT-03/useService.ts:118` (`DeliveryRequestSaveDeliveryRequestDocument`) -> BFF `stk/delivery-request/delivery-request.resolver.ts:186-265` (lưu MRP, rồi nếu thành công `wmsSync.updateDeliveryRequest` bọc `apiLog.fireAndLog` — **không saga**) -> gRPC `DeliveryRequestService.SaveDeliveryRequest` -> `delivery-request.controller.ts:9` -> `delivery-request.repository.ts:50` (`applyRowsSaveBulk` `:896`...). Hai rpc WMS gọi vào MRP: `deliveryRequestValidateDataOutAcc`/`UpdateAccOutBound` (`resolver:272-321`, **truyền `coCd: ''`** để service tự lấy từ JWT).

### 5.5 Admin (UI_ADM_*) không đi qua service MRP
FE `admin/UI_ADM_00x` -> BFF `presentations/mrp/resolvers/com/**` -> usecase COM (`domains/com/**`, gRPC tới COM `COM_GRPC_ENDPOINT`). Service MRP chỉ có `WarehouseMgmtService`. Các proto `adm/auth|authority_management|batch_management|popup_role_management|user_management` được khai báo nhưng service **không implement** (0 `@GrpcMethod`) — phần này đã chuyển sang COM [ĐX về thiếu implement; GĐ về lý do].

---
## 6. Đối chiếu FE page <-> BFF <-> service

### 6.1 Phương pháp
(a) Script đọc 202 operation trong `client.graphql` + `queries/*` (10 op), so root field với schema BFF -> **0 thiếu** (ngoại trừ 2 op `mrpQuery/mrpMutation` trong `mrp-bridge.ts` = dead). (b) Script đối chiếu 342 rpc proto MRP với `@GrpcMethod('Svc','Rpc')` trong service. (c) Đọc mẫu code.

### 6.2 Khoảng trống backend [ĐX]
| Thiếu | Chi tiết |
|---|---|
| `CustOrderService.ExportExcelBOM`, `ExportTemplateImportCo` | Có trong proto/BFF (`cust-order.resolver.ts:200` `exportTemplateImportCo`, `:212` `exportExcelBOM`), FE gọi `ExportExcelBomDocument` (`MGT-ORD-01/useService.ts:247`) nhưng service không có `@GrpcMethod` (grep `ExportExcelBOM|ExportTemplateImportCo` trong `saas-mrp-service/src` = rỗng) -> gRPC UNIMPLEMENTED khi người dùng bấm |
| `ApiMonitorService.GetBravoApiLogVO` | proto có, service không (không rõ có FE dùng) |
| `FileRegistrationService.ManagerFile` | proto có, service không [GĐ: ít dùng] |
| ADM (auth/authority/batch/popup_role/user_mgmt) | chuyển COM |
| `MrpGatewayProtoService.Forward` | không implement; `CustomerOrderGatewayService` (6 rpc) có |

### 6.3 Bảng trạng thái trang (70 trang) — "đủ 3 tầng" = FE có GraphQL thật + BFF có resolver + service có rpc
Mọi trang dưới (trừ dòng "legacy") đều có ≥1 op GraphQL typed, tồn tại ở BFF và rpc tương ứng tồn tại ở service (trừ ghi chú). **Số liệu `proposal.md` (6 hoàn thành/29 còn lại, nhiều trang "stub") đã lỗi thời so với code**: các trang "Minimal Stubs — Monitoring" nay 190-450 dòng và có op thật.

| Nhóm | Trang (số dòng page.tsx; số op) | Ghi chú đối chiếu |
|---|---|---|
| management | MGT-COM-01 (293;8) partner, MGT-COM-03 (475;5) category, MGT-LOC-01 (277;2) location, MGT-MAT-01 (128;4), MGT-MAT-02 (541;15, modal 908 dòng) | MAT-02 gộp 2 trang webix; supplier đã port |
| product-bom | MGT-PRO-01 (853;13, BOM), MGT-PRO-02 (479;6, product list) | |
| customer-order | MGT-ORD-01 (857;11), -02 (342;1), -03 (362;2), -04 (491;4), -05 (564;6), -16 (285;4) | ORD-01: Export BOM/Template lỗi §6.2 |
| purchasing | MGT-ORD-07 (533;6), -08 (483;6), -12 (705;6), -13 (513;3), MGT-PUR-01 (891;8), MGT-PUR-02 (497;4) | PO có saga LGS |
| consumption | MGT-ORD-06 (405;3), -09 (458;5), -10 (349;5), -11 (204;1), -15 (255;3) | ORD-11 `MaterialHistoryModal.tsx:20` TODO(backend): chỉ hiển thị 1 dòng (thiếu query dedicate-history theo material) |
| contract | MGT-RPT-02 (390;2), MGT-RPT-04 (384;2), STK-OUT-05 (268;1), STK-OUT-DTL (323;3), STK-REC-01 (494;3), -03 (452;3), -04 (600;3) | STK-REC-01 `page.tsx:103,482` & STK-REC-03 `:98,447` TODO(backend): `stockReceivingSearchData`/`ibProdDoGetIbProd` chỉ trả header, thiếu chi tiết; picker PO/Material/Import chưa port => **trang nhập chưa hoàn chỉnh** |
| delivery | STK-OUT-01 (782;8), -02 (354;2), -03 (822;6), -04 (366;2) | OUT-03 `:467` TODO(backend): PrintExcel cần fileData base64 |
| monitoring | ADJ-HIS-01, MGT-API-01, MGT-RPT-01/-03/-05/-06, STK-DED-01, STK-HIS-01/-02, STK-INV-01..07, STK-REC-02, WTZ-HIS-01 (19 trang, 189-447 dòng, 1-7 op) | STK-INV-04 `useService.ts:33,163` TODO(backend): import Excel đối soát chưa có GraphQL |
| admin | UI_ADM_001/002/003/008/023/026, MRP_SYS_03 (7 trang) | đi qua COM (§5.5) |
| system | warehouse (329 + Modal 328) | `WarehouseMgmtService` (3 rpc) |
| **legacy/stale** | `stock/*` (8 trang 104-207 dòng), `report/MGT_RPT_03` (132) | trùng chức năng với trang mới; một số gọi REST không tồn tại (§2.5) |
| placeholder | `(dashboard)/page.tsx` (14 dòng) | chỉ tiêu đề |

Trang legacy webix (`WMS/mrp/.../router-definitions.yml` 79 page id) **chưa có trang Next.js**: DASHBOARD, MRP-SYS-02, UI_ADM_006/015/022/024, MGT-COM-02, MGT-MAT-03/04, STK-ADJ-01/02, STK-MOV-01..05, STK-CYC-01..03 (19) [ĐX so khớp id; chưa kiểm tra xem các route này còn được dùng trong legacy hay không -> GĐ rằng nhiều route chỉ là định nghĩa thừa].

---
## 7. Database

- Engine PostgreSQL (`pg` 8.21; `type:'postgres'` `tenant-datasource.manager.ts:~38`). Legacy: PostgreSQL 42.2.19 (`WMS/mrp/build.gradle`), DB dev `MRP_DEV`; còn `libs/ojdbc8.jar` (Oracle driver — di sản, `mapper` dùng cú pháp Postgres).
- Mô hình tenant mới: **mỗi tenant 1 database `saas_<coCd>` + schema `<coCd>`** (chữ thường), mọi bảng không schema-qualify, `SET search_path TO <coCd>, public` mỗi request (`tenant-datasource.manager.ts:49-50`, `user-context.interceptor.ts:78`). Legacy: 1 DB, tách bằng cột `co_cd` (không có TenantContext) [ĐX].
- 44 entity (`src/entities/*`), bảng: `adm_sys_cfg`, `mdm_whs`, và `mrp_*`: `cate, mtrl, smlr_mtrl, cust, cust_mtrl, cust_api, cust_dtl_api, prod, bom, bom_dtl, bom_his, bom_dtl_his, attr, attr_val, cust_ord, cust_ord_dtl, cust_ord_his, cust_ord_dtl_his, cust_ord_dest, pur_ord, pur_ord_dtl, pur_ord_his, pur_ord_dtl_his, ib, ib_dtl, ob, ob_dtl, de_wo, invt, invt_his, invt_adj_his, invt_ded_dtl, invt_ded_his, wt_zn, wt_zn_his, wt_zn_ded, zn, aud, pay, duplicate_data`.
- Quan hệ/ràng buộc: **`@ManyToOne`/`@OneToMany`/`@Index` = 0**; PK composite `(co_cd, ...)` qua 87 `@PrimaryColumn` + 11 `@PrimaryGeneratedColumn` [ĐX]. Mọi join viết tay (`UPPER(a.co_cd)=UPPER(b.co_cd) AND ...`). `my_doc\ddl_xoilac_mrp.txt` (12 bảng, schema `xoilac`) cho thấy `mrp_cust_ord` PK `(co_cd, ord_no)`, **`mrp_cust_ord_dtl` không khai báo PK** [ĐX file]; chỉ 1 phần schema, **không có DDL đầy đủ/FK/index trong repo**.
- Migration: **không có** (không thư mục migrations; `synchronize:false` cả 2 datasource). DDL nguồn: `saas_db.sql` được nhắc trong `route-function-matrix.md` nhưng không có trong workspace [ĐX không tìm thấy `.sql` ngoài `saas-mrp-bff/docker/scripts/init.sql` — dữ liệu mẫu của template].
- Bảng ngoài MRP dùng qua COM (mã chung `adm_com_cd`, menu, user, saga `com_saga`) KHÔNG truy cập trực tiếp từ service mới (legacy truy cập `ADM_COM_CD` trực tiếp).
- `my_doc\dummy_data_mrp.sql`, `mrp_schema_dummy_data_v2.md`: dữ liệu giả cho tenant `xoilac`; chỉ tham khảo.
- Pool: mỗi tenant DataSource `extra.max = 3`, LRU tối đa 30 tenant, ttl 10 phút, `disposeAfter` destroy (`tenant-datasource.manager.ts:10-11,56`).

---
## 8. Auth/AuthZ & multi-tenant (tổng hợp)

Luồng: Portal đăng nhập -> cookie `token` (JWT RS256 do `factory-com-backend-service` ký) + `hcUserData` -> FE gửi Bearer -> **BFF verify RS256** (`jwt-auth.service.ts:16`) -> gắn token vào mọi gRPC -> **service verify lại** (`grpc-jwt.guard.ts:60` `jwtService.verifyAsync`, RS256 `app.module.ts`) -> `UserContextInterceptor` (`:71-97`): `usrCoCd` từ JWT -> regex `^[a-z0-9_]+$` -> DataSource tenant -> mở **một QueryRunner + transaction cho cả lời gọi gRPC**, `UserContextStorage` (AsyncLocalStorage) cung cấp `getManager()/getCurrentCoCd()/getCurrentUserId()` cho repository. Commit khi handler xong, rollback nếu lỗi.
- Tenant do JWT quyết định, FE không chọn [ĐX]. BFF ghi đè `coCd` (`{...input, coCd: user.usrCoCd}`); một vài repo vẫn nhận `params.coCd ?? getCurrentCoCd()` (vd `delivery-request.repository.ts:297`) — vô hại vì DB tách tenant, nhưng không nhất quán.
- Service-token: `x-service-token` (== `INTERNAL_SERVICE_TOKEN`, so sánh `timingSafeEqual`) cho phép gọi không có JWT; nếu không có JWT thì `UserContextInterceptor` lấy user từ header (`extractUserContext(metadata,false)` thực tế chỉ đọc `metadata.user` do guard gán -> với service-token-only, `userInfo` rỗng => `BadRequestException('Invalid tenant id')` trừ khi `@Public()`, mà `@Public()` không được dùng ở đâu [ĐX grep]). Tức "cron/service-to-service không user" hiện **không chạy được** [GĐ].
- AuthZ: xem §3.4 — không RBAC server-side cho MRP; FE `usePageAuth` chỉ ẩn nút.
- Rủi ro hiệu năng/độ ổn định: connection giữ suốt thời gian lời gọi gRPC (kể cả khi chờ gọi gRPC WMS trong `sync-available`/`validation-wh`) với `max:3`/tenant/instance -> tắc pool khi tải cao; LRU `ttl` 10 phút không `updateAgeOnGet` => DataSource có thể bị `destroy` khi vẫn đang phục vụ request dài [GĐ về hành vi lru-cache 7].
- Legacy: Spring Security + JWT cookie, `PageAuthFilter` theo `router-definitions.yml`, 64 `@PreAuthorize(hasPermission...)` trên 397 endpoint (phủ một phần) [ĐX].

---
## 9. Giao tiếp & tích hợp

| Kênh | Chi tiết | File cấu hình |
|---|---|---|
| FE -> BFF | GraphQL HTTP `${NEXT_PUBLIC_MRP_BFF_URL}/graphql` (dev: `http://mrp.localhost.saas:9094`); REST `/rest/...` (axios `restClient`, chỉ còn `upload.ts` + legacy pages) | `saas-mrp-fe/env/.env.*`, `src/graphql/client.ts` |
| BFF -> MRP service | gRPC `MRP_GRPC_ENDPOINT` (default `localhost:50054`; env.dev xem file) ~90 proto `app/mrp/**` | `saas-mrp-bff/src/domains/mrp/grpc/mrp.grpc.setup.ts`, `src/infrastructure/configuration/index.ts` |
| BFF -> COM | gRPC `COM_GRPC_ENDPOINT` (user, menu, company, code, upload file, saga state, access-permission) | `domains/com/**`, `infrastructure/grpc/access-permission*.ts` |
| BFF -> LGS | gRPC `LGS_GRPC_ENDPOINT` (default `0.0.0.0:50057`): `app.logistics.integration.v1` customer_order, purchasing_order, stock_receiving; saga | `domains/lgs-integration/lgs-integration.grpc.setup.ts` |
| BFF -> MES | gRPC `MES_GRPC_ENDPOINT` (default `0.0.0.0:50056`): `app.mes.integration.v1` warehouse_outbound (**usecase tồn tại nhưng không resolver MRP nào dùng** [ĐX]); đồng bộ CO qua `domains/mes` (`mesCoDetail`) | `domains/mes-integration/*` |
| BFF -> WMS | gRPC `WMS_GRPC_ENDPOINT` (default `0.0.0.0:50055`): `app.wms.integration.v1` receiving_plan, audit_info, delivery_request_sync | `domains/wms-integration/wms-integration.grpc.setup.ts` |
| Service -> WMS | gRPC `WMS_GRPC_ENDPOINT`: `wms_query.proto` (tra cứu receiving order/audit info/inventory history), `delivery_request_sync`, `receiving_plan` | `saas-mrp-service/src/domains/connectServices/wms/**`, `domains/wms/*` |
| Service expose cho dịch vụ khác | `app.mrp.integration.v1` (`MrpOrderProgressService` 3 rpc, `MrpBomDataService` 1, `MrpWmsLookupService` 5), `feature_public.*` (customer, category, product, material, sku_public, bom_consume/update...), `gateway.CustomerOrderGatewayService` | `helpers/setup.ts`, `domains/integration/**`, `domains/feature-public/**` |
| Message broker | **không có** (không Kafka/Rabbit/Redis dùng thật) | — |
| REST nội bộ | Chỉ `ApiMonitorController` (`api/apiMonitor/getListDataApi`) và `ComUploadFileController` (GET `api/com-upload-file/*`, kiểm quyền theo `usrCoCd` vs `fileCoCd`, `ComUploadFileController:~40-60`) trong BFF | `presentations/com/controllers/*` |
| Webix | Không còn tích hợp trực tiếp trong stack mới (legacy FE Webix nằm trong `WMS/mrp/front-end`) | — |
| Log gọi API ngoài | `ApiLogClient.fireAndLog` ghi lịch sử gọi MES/WMS/LGS (`common/api-log`) | |
| Proto contract | `saas-protobuf` (v0.1.77, buf; `dist/` cũng commit) — do agent khác audit | `saas-protobuf/src/app/mrp/**` |

Legacy ↔ Bravo/Logistic/MES (REST/GraphQL public API): `WMS/mrp/.../publicAPIs/services/{bravo,logistic,mes}` (63 file) + `resources/mappers/bravoAPI` — **stack mới không có tương đương Bravo** (grep 'bravo' trong `saas-mrp-service/src` = 0 file [ĐX]; BFF chỉ còn nhắc ở code MES role).
Luồng WMS->MRP lịch sử (`chat-trace-outbound-api.md`, 2026-05-26): WMS `saveDelivery` gọi `POST /api/deliveryreq/validateDataOutAcc` & `/updateActOutbound`; MRP legacy ghi 7 bảng rồi (chỉ tenant `SAMBU`) gọi MES `createWarehouseOutbound` không check kết quả. Bản mới: gRPC `DeliveryRequestService.ValidateDataOutAcc/UpdateAccOutBound` (xem §12.4).

---
## 10. Test, CI, Docker, deployment, env

| Hạng mục | FE | BFF | Service |
|---|---|---|---|
| Test | 0 (không framework) | 39 file test, 0 MRP | 0 file (`test/jest-e2e.json` chỉ cấu hình, `testRegex .test.ts$`) |
| CI (`.gitlab-ci.yml`) | include `deployment/.gitlab-ci-dev.yml`, `-uat.yml` (production/test **bị comment**); stages build/deploy/clean | tương tự | tương tự |
| Bước CI | `docker build` -> push registry -> `docker run` trên runner tag `saas-fe-dev`/`saas-be-dev`; chỉ chạy khi MR vào `develop` (build) và push `develop` (deploy). **Không có lint/test/tsc** | idem | idem |
| Dockerfile | `deployment/Dockerfile.{dev,prod}` node:20-alpine, multi-stage, `yarn start`, HEALTHCHECK wget | idem (node:20) | node:20-bullseye, `yarn start:prod`, HEALTHCHECK wget trên cổng gRPC |
| Env | `env/.env.{dev,local,template}` **được commit** (tracked); template dùng `${VAR}` + `envsubst` ở CI | idem (`.env.dev` chỉ chứa endpoint) | `.env.dev/.local` literal cho `DB_HOST/PORT/NAME/USERNAME`, không có `DB_PASSWORD`/`JWT_PUBLIC_KEY` literal (template dùng placeholder) |
| Hook | Husky pre-commit | Husky | Husky: `lint:fix`, `format`, `lint`, `build`, `git add` (hook tự add file) |
- Cleanup job chạy `docker volume prune -f`, `docker container prune` trên runner dùng chung [ĐX `saas-mrp-service/deployment/.gitlab-ci-dev.yml`] — rủi ro cho container khác [GĐ].
- Legacy `WMS/mrp/.gitlab-ci.yml` include 8 pipeline môi trường (`pre-dev, uat, staging, production, production-idc, production-idc-v2, production-sambu, pre-uat`) — legacy đang phục vụ khách hàng (Sambu/IDC) song song [ĐX tên file include].

---
## 11. Chất lượng & rủi ro (tổng hợp, kèm bằng chứng)

| # | Mức | Vấn đề | Bằng chứng |
|---|---|---|---|
| 1 | Cao | Không có test tự động cho MRP; CI không chặn lint/type/test; TS lỏng (FE bỏ qua lỗi build) | §10; `next.config.mjs:9`; tsconfig BFF/service `strictNullChecks:false` |
| 2 | Cao | Không RBAC server-side cho op MRP | §3.4 (giao ∅) |
| 3 | Cao | Chức năng người dùng bấm được nhưng backend thiếu: Export BOM / Template import CO | §6.2 |
| 4 | Cao | Không có migration/DDL, không FK/index khai báo; schema tenant do thủ công ngoài repo | §7 |
| 5 | Trung | Parity nghiệp vụ không đầy đủ so với legacy (outbound actual, status name, MES sync SAMBU...) | §5.1, §12.4 |
| 6 | Trung | Domain logic/saga/orchestration trong BFF (trái rule), saga recovery chưa hoàn thiện, MES sync fire-and-log không compensate | §3.6 |
| 7 | Trung | Giữ connection/transaction suốt lời gọi + pool 3/tenant; LRU ttl 10' có thể đóng DataSource đang dùng | §8 |
| 8 | Trung | Không phân trang server-side, trả toàn bộ list; N+1 theo item trong delivery request | §4.3 |
| 9 | Trung | Code chết/trùng: FE `stock/*`, `useMrpApi`, rewrites stale, deps không dùng; service `report/*` stub, `public-apis/*` stub; BFF template TypeORM/redis/socket, nhân bản MES/LGS | §2.5, §3.8, §4.5 |
| 10 | Trung | FE upload ảnh gọi REST không tồn tại; FE `/unauthorized` không có; legacy REST `exportExcel` không có | §2.5 |
| 11 | Thấp | `any` nhiều (FE 47, BFF 98 + 92 `as unknown as`, service 738); controller service dùng `any` thay type proto | §3/§4 |
| 12 | Thấp | `postinstall` FE copy từ `../saas-mes-fe` ; monkey-patch `ClientGrpc.getService` | §2.3, §3.4 |
| 13 | Thấp | Env file được commit (không thấy secret literal trong 3 repo mới; legacy có `management.security.jwt.secret` & mật khẩu dev DB/mail literal trong `application*.properties` — chưa đọc giá trị) | §10, §12.5 |
| 14 | Info | Tài liệu `my_doc/code_review_mrp_service.md` mô tả bản Java đã thay thế; `.cursor/rules/proposal.md` (2026-04-27) tả trạng thái đã lỗi thời | §0, §6.3 |

---
## 12. WMS/mrp — repo MRP legacy (Java Spring Boot)

### 12.1 Stack [ĐX `build.gradle`]
Spring Boot 2.4.1 (Gradle), Java 1.8, `mybatis-spring-boot-starter 2.0.1`, PostgreSQL JDBC 42.2.19, Spring Security + `java-jwt 3.3.0`, Thymeleaf (+layout dialect) (trang login/phục vụ shell), WebSocket (cấu hình `ws.enable=false`), Spring Mail, Actuator + Micrometer Prometheus, Apache POI 4.1.0 (báo cáo Excel), opencsv, Lombok, JUnit 4.12 (không thấy test). FE: Webix 7.0.0 + SCSS + build script (`front-end/package.json`), 3 locale `en/ko/vi`. Docker: `deployment/Dockerfile` (jre-8 từ registry nội bộ `10.0.0.89:5555`), jar `mrp.jar`, port 8080.

### 12.2 Cấu trúc package (`src/main/java/com/clv/mrp`, 893 file .java, ~64.041 dòng; 144 mapper XML ~25.824 dòng, **726 statement MyBatis**; 397 endpoint `@*Mapping`)
| Package | Vai trò | Controller | Ghi chú |
|---|---|---|---|
| `adm` | Auth, Authority, Batch, Button, Code, Company, Item, Menu, PopupRole, SystemConfig, User, Warehouse (+email) | 12 | -> chuyển COM ở stack mới |
| `mgt` | Customer Order, PO Creation/Planning, Purchasing, Material, BOM, Category, Partner, CO Calculation (common/ForWH/Single/Sambu/SambuV8), Plan Shipment, Total Consumption... | 32 | 1-1 với `app.mrp.mgt.*` proto/service mới |
| `stk` | Inbound/Receiving, Inventory, Dedicate, Delivery Request/Work Order, Outbound, Reconciliation, Audit, Sync... | 29 | 1-1 với `app.mrp.stk.*` |
| `common`, `featurePublic`, `uiReport` | Generate key, file, show user, public APIs (bom consume/update, material info...), báo cáo | 5/6/5 | |
| `publicAPIs` | Client gọi Bravo(kế toán), Logistic, MES (models+services) | 0 | stack mới: stub |
| `report`, `wms`, `config`, `ws` | POI exporter (20 class *Report*), mapper wms, cấu hình security/router/locale | | |
- Entry: `com.clv.mrp.Application`; routing trang bằng `router-definitions.yml` (79 page id) + `PageAuthFilter`; controller thuần REST `/api/...` (vd `CustOrderController` `@RequestMapping("/api/custOrd")`).
- Bảng DB: cùng tập `mrp_*` + `adm_*` (`ADM_COM_CD`...). Truy cập 100% MyBatis XML (không JPA).

### 12.3 Mức tương ứng với stack mới
- Tên nhóm proto/service mới bám sát tên controller legacy (AdjustDedicatePopup, ApiMonitor, BomRegister, COTotal, CoCalculation*, DeliveryRequest... — so khớp danh sách) [ĐX]. 96 proto service vs 79 controller legacy (một số service mới gộp/ tách, thêm `integration`, `gateway`, `feature_public.{customer,category,product,material}`).
- Service mới = **port SQL tay từ MyBatis XML sang QueryBuilder/raw SQL** (comment "Ported from legacy POPlanningMapper.xml#getListPoPlanning" `po-planning.repository.ts:54`; "Port of legacy MrpStockReceivingServiceImpl.saveRcvDataDetail" `inbound.repository.ts:244`).
- Chưa có công cụ kiểm tra parity tự động (không test). Số lượng dòng: legacy mapper 25.8k dòng XML vs service 22.6k dòng TS/ 726 statements.
- Legacy vẫn là nhánh production cho khách (nhánh `production-sambu` cập nhật 2025-11-14, `mrp-pre-dev` 2025-11-12).

### 12.4 Sai khác nghiệp vụ đã xác minh (legacy vs mới)
1. `updateActOutbound`/`UpdateAccOutBound`: legacy (trace trong `chat-trace-outbound-api.md`, 7 bước + nhánh `moveAvailableFromDedicate` + `ADV_QTY` + insert `mrp_invt_ded_his`, `mrp_invt_his` + MES cho SAMBU). Mới (`delivery-request.repository.ts:296-370`): chỉ UPDATE `mrp_de_wo.act_qty`, `mrp_invt.bkg_qty`, `mrp_invt_ded_dtl.out_qty` + INSERT `mrp_ob_dtl`/`mrp_ob` — **thiếu lịch sử inventory/dedicate, thiếu move-available, thiếu MES**.
2. `validateDataOutAcc`: legacy 5 điều kiện lỗi (gồm `Total Outbound > Total Consume`, dedicate remain); mới 2 điều kiện (vượt planned qty, `bkg_qty < acc`) (`:236-290`) [ĐX].
3. `custOrdSearch`: xem §5.1.
4. `MesIntegrationWarehouseOutboundUseCase` chưa được gắn vào luồng outbound MRP (grep).
Các điểm 1-2 nên xác minh với nghiệp vụ trước khi cho tenant dùng luồng WMS->MRP mới.

### 12.5 Rủi ro/Tech debt legacy
Spring Boot 2.4.1/Java 8 EOL; `application.properties` có `management.security.jwt.secret` literal (không đọc giá trị), `application-development.properties` có mật khẩu DB/mail literal [ĐX dạng literal]; `management.endpoints.web.exposure.include=*` và typo `exposure.exposure.exclude` trong `application-deployment.properties` [ĐX dòng cấu hình]; 397 endpoint chỉ 64 `@PreAuthorize`. Working tree có thay đổi chưa commit `POPlanningService.java`.

---
## 13. Đối chiếu tài liệu tham chiếu với code thực
| Tài liệu | Nhận định |
|---|---|
| `.cursor/rules/proposal.md|design.md|tasks.md` (2026-04-27) | Quy ước đúng với code (3-file pattern, message code, `getCurrentCoCd`); trạng thái trang (6 xong / 12 skeleton / 13 stub) **đã lỗi thời**: 70 trang tồn tại, hầu hết có op thật; còn gaps cụ thể ở §6.3. Nhắc `saas-mrp-fe-webix` không có trong workspace |
| `my_doc/code_review_mrp_service.md` | Mô tả bản Java (gRPC wrapper Java 8) đã bị thay 2026-04-22 -> không áp dụng cho HEAD |
| `my_doc/mrp-bff_code_review_report.md` | Nói BFF có Redis Pub/Sub + WebSocket: không có code dùng (chỉ dependency) |
| `my_doc/ddl_xoilac_mrp.txt`, `mrp_schema_dummy_data_v2.md` | DDL một phần 12 bảng tenant `xoilac`; không đủ 44 bảng |
| `chat-trace-outbound-api.md` | Trace của **legacy Java** (đường dẫn `mrp/src/main/java/...`), chính xác về legacy; đối chiếu mới ở §12.4 |

---
## 14. Điểm thiếu thông tin / câu hỏi mở
1. Menu sản xuất (COM) trỏ tới URL nào: `/contract/STK-REC-01` hay `/stock/STK_REC_01` (rewrite)? Quyết định trang legacy `stock/*` còn sống không.
2. Schema DB tenant thực tế (DDL đầy đủ, FK, index, constraint) nằm ở đâu? Ai chạy tạo schema `saas_<co>`? (Không có migration.)
3. Stack mới đã chạy production cho tenant nào? (CI chỉ dev/uat; `production` pipeline bị comment). Legacy `production-sambu` còn là bản chính?
4. Cron/service-to-service (INTERNAL_SERVICE_TOKEN) đang dùng thật ở đâu (WMS/MES gọi MRP)? Với service-token-only hiện throw 'Invalid tenant id' trừ khi `@Public()` — chưa thấy dùng.
5. `ExportExcelBOM`/`ExportTemplateImportCo` có kế hoạch implement hay phụ thuộc nhánh khác?
6. Việc đẩy MES `createWarehouseOutbound` (legacy: chỉ SAMBU) sau outbound mới được thực hiện ở đâu (WMS?) — nhánh hiện tại tên `sync-data-WMS-to-MES`.
7. `ScheduleModule.forRoot()` có nhưng không có `@Cron/@Interval` trong service (saga recovery chạy bằng setInterval ở BFF) — có job nền nào khác không?
8. Bravo/Logistic public API của legacy có cần port không (stack mới stub)?
9. Không chạy được ứng dụng/ test (không node_modules, không DB) nên mọi nhận định runtime là suy luận từ code.
