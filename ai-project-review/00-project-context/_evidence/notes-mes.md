# Audit MES: saas-mes-fe / saas-bff / saas-mes-domain

Ngày audit: 2026-11-28. Chỉ đọc code (không chạy build/test, node_modules không được cài trong 3 repo nên phiên bản "resolved" lấy từ `yarn.lock`).
Ký hiệu: **[ĐX]** = đã xác minh (có file:dòng hoặc lệnh grep/git), **[GĐ]** = giả định/suy luận. Đường dẫn tương đối so với `d:\HoangHao\CLV\SAAS_Internal\`.

---------------------------------------------------------------------------------------------------

## 0. Tóm tắt kiến trúc và phát hiện chính

```
saas-mes-fe (Next.js, :3006 dev)  --GraphQL/HTTP + socket.io-->  saas-bff (NestJS Apollo, :9095/9096)
                                                                   |-- gRPC --> saas-mes-domain (NestJS gRPC microservice, :50056) --> PostgreSQL (DB-per-tenant)
                                                                   |-- gRPC --> MRP "feature_public" services (MRP_GRPC_ENDPOINT :50054)   (master data: material/category/product/customer/CO gateway)
                                                                   |-- gRPC --> LGS domain (LGS_GRPC_ENDPOINT :50057)                         (logistics - 68 ops)
                                                                   |-- gRPC --> COM backend (COM_GRPC_ENDPOINT)                               (auth/company/language/menu/upload/permission)
saas-mes-domain --gRPC--> MRP (bom-data, category, customer, CO gateway, material, order-progress, product)  và  LGS (booking-activity, export-booking, export-customer-order)
saas-wms-bff / saas-mrp-bff --gRPC--> saas-mes-domain  (MesIntegrationWarehouseOutboundService.CallMesCreateWarehouseOutbound)  [ĐX]
Redis pub/sub: domain publish REDIS_CHANNEL_MES_LINE_MONITORING -> saas-bff subscribe -> socket.io -> FE
```

1. **saas-bff KHÔNG phải BFF riêng của MES** mà là gateway dùng chung cho **MES + LGS (logistics) + COM (auth/company/menu/language/upload)**. [ĐX]
   - `saas-bff/README.md:3`: "aggregates data from multiple gRPC domain services (MES, LGS, COM)".
   - `saas-bff/src/app.module.ts:4-19` import ResolversModule (mes), LogisticResolversModule, AuthModule, ComCompany/ComLanguage use cases.
   - Số resolver op (grep `@Query/@Mutation` trong `src/presentations/**/*.resolver.ts`): tổng 203 = mes 119, logistics 68, com 14, auth 2.
   - Cả `saas-mes-fe` và `saas-lgs-fe` trỏ cùng `NEXT_PUBLIC_BFF_URL=...:9096` (env/.env.local), còn `saas-wms-fe` -> `saas-wms-bff` (:9095), `saas-mrp-fe` -> `saas-mrp-bff` (:9094). [ĐX]
   - Đúng ra là "MES+LGS BFF"; phần master data (material/category/product/customer) trong bff MES thực chất chỉ là proxy sang **MRP** (xem mục 7).
2. **Mô hình tenant: database-per-tenant (`saas_<usrCoCd lowercase>`, schema = `<usrCoCd>`)**, chọn từ claim `usrCoCd` trong JWT RS256 do COM ký. [ĐX] `saas-mes-domain/src/infrastructure/tenant/tenant-datasource.manager.ts:46-50`, `interceptors/user-context.interceptor.ts:66-125`. Lịch sử git: 2025-12-24 "schema for each request", 2026-02-23 "SaaS-0: Tenant per Database" (Dai Ho).
3. Song song vẫn còn cột `co_cd` trong mọi bảng và **client truyền `coCd` trong payload** (FE lấy từ cookie `hcUserData`) -> filter `coCd` ở domain là legacy, không đối chiếu với JWT (phù hợp memory "MES tenant filter legacy coCd vs tenant"). [ĐX]
4. Rủi ro/điểm lạ nổi bật (chi tiết ở mục 9): RBAC ở BFF là **fail-open** (46/119 op MES không có rule, 31 trong đó là mutation); WebSocket tin `userId/coCd` do client gửi; hard-code tenant `SAMBU`; Cron lưu lịch sử line-map **không bao giờ chạy** sau khi đổi sang tenant-per-DB; không có thư mục migration; test FE chỉ là boilerplate, test domain có file stale; CI không có stage test/lint; pool DB mỗi tenant `max: 3` + transaction bao trọn mỗi request.

---------------------------------------------------------------------------------------------------

## 1. Mục đích nghiệp vụ MES (từ code)

[ĐX từ tên entity/bảng/resolver/FE page, đọc code các luồng chính]. Nhà máy may mặc/đóng gói theo đơn khách (tenant mẫu: `SAMBU`), người dùng: planner, line manager/PIC, nhân viên kho vật tư, vận hành sàn (dashboard realtime), admin phân quyền.

Khái niệm nghiệp vụ thật có trong code:

| Khái niệm | Bảng (entity) | Ghi chú |
|---|---|---|
| Customer Order (CO) + detail theo SKU + destination | `mes_cust_ord_dtl`, `mes_cust_ord_dest` | Master CO nằm bên **MRP**; MES giữ phần detail theo SKU, ob_qty (xuất), tiến độ. Unique `(co_cd, ord_no, sku_id)` (`customerorderdetail.entity.ts:24`) |
| CO Planning (smart plan) | `mes_cust_ord_pln` | Lập kế hoạch sản xuất theo line, ngày bắt đầu, working day, ngày giao; forward/backward scheduling có tính ngày nghỉ line + Chủ nhật (`domain.customerOrderPlan.service.ts:395-690`) |
| Line / Employee / Location code (line map) / PIC | `mes_line`, `mes_empe`, `mes_line_map`, `mes_line_map_rpt`, `mes_pic`, `mes_line_pic_his`, `mes_line_pln`, `mes_line_hol` | Chuyền sản xuất, nhân sự theo chuyền, vị trí ngồi (seat), lịch nghỉ line |
| PDA submission (kết quả sản xuất quét bằng PDA) | `mes_pda_his` (op type, quality Qualified/Defective, qty, box, line, pic) | Mobile/PDA gọi `createPDAHist`, `createPackingConfirm`; kích hoạt realtime dashboard |
| Box / packing | `mes_bx` | `getBoxes`, `bulkCreateBoxes`, `deleteBoxes` |
| BOM, BOM consumption (with/without BOM), SKU monitoring | `mes_bom`, `mes_bom_dtl`, `mes_bom_his`, `mes_bom_dtl_his` | Lấy BOM từ MRP (`syncBomFromMrp`), phân bổ vật tư cho SKU |
| Inbound product (sản phẩm hoàn thành nhập kho) / Outbound product (xuất hàng, gắn booking LGS) | `mes_ib_prod`, `mes_ob_prod`, `mes_ob_prod_dtl` | OB No sinh dạng `OB{ddMMyyyy}{seq6}` (`domain.outbound.service.ts:343-361`) |
| **Warehouse outbound (vật tư từ WMS xuất sang MES)** | `mes_wh_ob`, `mes_wh_ob_dtl` | Nhận từ WMS/MRP qua gRPC saga; MES xác nhận (confirm) |
| Inventory / inventory-by-material | (query trên bảng trên + MRP progress) | WMS stock % / MES stock % lấy từ MRP `order-progress` |
| RBAC theo menu/button | Quản lý bên COM; MES chỉ gọi `checkUserPermission` | Mã nút `BTN_CODE` ở FE `constant/button-codes.ts` |
| Audit gọi API ngoài | `com_api` | `ComApiEntity` |

**Quan hệ với MRP/WMS/LGS** [ĐX]:
- MRP -> MES: MES **kéo** master data theo yêu cầu (read-through gRPC): `domains/connectServices/mrp/usecases/{bom-data,category,customer,customer-order-gateway,material,order-progress,product}` (tất cả `MRP_GRPC_ENDPOINT`, mặc định `0.0.0.0:50054`). Có proto saga `app/mes/integration/v1/customer_order.proto` (MRP đẩy CO sang MES) nhưng **domain không có controller triển khai** (grep `MesIntegrationCustomerOrder` trong `src` = 0) -> chưa hiện thực/ở nhánh khác. [ĐX]
- WMS -> MES (outbound vật tư): `saas-wms-bff/src/presentations/wms/resolvers/stk/delivery/delivery.resolver.ts:272` và `mobile-delivery.resolver.ts:314` gọi `callMesCreateWarehouseOutbound` (kèm `apiLog.fireAndLog`, best-effort); `saas-mrp-bff/.../out-bound-detail.resolver.ts:84` gọi tương tự (comment "best-effort, MES failure doesn't block user"). Phía MES nhận ở `saas-mes-domain/src/domains/warehouseoutbound/domain.warehouseoutbound.integration.controller.ts:23`. Có `revertCreateWarehouseOutbound` (compensation) nhưng không thấy caller tự động revert (WMS-bff chỉ log) [ĐX bằng grep revert chỉ có ở mrp-bff usecase, GĐ về việc không được gọi].
- Tài liệu root `chat-trace-outbound-api.md` (ngoài phạm vi, chỉ đối chiếu): luồng legacy Java MRP `updateActOutbound` gọi MES `createWarehouseOutbound`, chỉ cho tenant SAMBU, không rollback nếu MES lỗi. Pattern này được port sang saga gRPC. [ĐX nội dung tài liệu, chưa đối chiếu code Java]
- MES -> LGS: `domains/connectServices/logistic/usecases/*` (booking-activity, export-booking, export-customer-order). Gọi `updateExpBkgNotCreate` khi xác nhận outbound **đang bị comment** (`domain.outbound.service.ts:395-407`: "Currently disable calling logistic service"). [ĐX]

---------------------------------------------------------------------------------------------------

## 2. Repo: `saas-mes-fe`

### 2.1 Thông tin git [ĐX]
- Nhánh hiện tại `feature/SAAS-wms-outbound`; `develop` là nhánh mặc định (`origin/HEAD -> origin/develop`). Feature branch so với develop: 0 commit sau, 1 commit trước (develop...HEAD = `0 1`: commit "disabled some columns" 2026-05-25, Hoang Hao Nguyen). Working tree có 1 file sửa chưa commit: `src/app/(dashboard)/material-detail/page.tsx`.
- Commit đầu 2024-01-26 ("Init project FE-MES", NguyenAnhNha); commit cuối 2026-05-25. 1490 commit (2024: 924, 2025: 436, 2026: 130). Top author: hieu.nguyen 246, Nguyen Huu Hoang 120, thytrancyberlogitec 98, Thanh Quach 94, Tran Hoang Truc 90. 123 remote branch (nhiều nhánh theo ticket số: line, co-planning, pda-history, ...).

### 2.2 Tech stack (package.json + yarn.lock resolved) [ĐX]
| Hạng mục | Khai báo | Resolved |
|---|---|---|
| Next.js (App Router, turbopack dev, `src/proxy.ts` thay middleware) | ^16.2.3 | 16.2.6 |
| React | ^19.0.5 | 19.2.6 |
| GraphQL client | @apollo/client 3.8.8 + @apollo/experimental-nextjs-app-support ^0.5.2 | 3.8.8 |
| Codegen | @graphql-codegen (typescript, typed-document-node, near-operation-file, typescript-msw), `codegen.setup.ts`, `scripts/replace.js` | - |
| State | zustand 4.4.6 + auto-zustand-selectors-hook (10 store trong `src/stores/`) | 4.4.6 |
| UI | `@clt-saas-ui/saas-common-ui` 0.1.38 (96 file import), Tailwind 3.3.5, flowbite-react, @geist-ui/react, headlessui, heroicons; **antd ^6** chỉ dùng ở 2 file (`box-management/page.tsx:5`, `AntdProvider.tsx`) | antd 6.4.2 |
| Bảng | @tanstack/react-table ^8 | - |
| Chart | chart.js ^4 + react-chartjs-2 | - |
| Realtime | socket.io-client ^4.8 | - |
| i18n | i18next + react-i18next; `src/i18n/i18n.ts` init với `resources: {}` (bản dịch nạp động từ BFF `getLanguageTranslation`) | - |
| Excel | exceljs, xlsx | - |
| Auth helper | jwt-decode, js-cookie | - |
| Test | jest 29.7 + RTL + MSW 1.x (`__mocks__/`) | - |
| Lint/format | eslint ^9 (flat config `eslint.config.mjs`), prettier, husky + lint-staged | - |
| TypeScript | ^5.2.2 | 5.9.3 |
Không có contentlayer. `.nvmrc` = v18.16.0 nhưng Dockerfile dùng node:20 và Next 16 yêu cầu Node mới hơn [ĐX .nvmrc/Dockerfile; GĐ về yêu cầu Node của Next 16] -> `.nvmrc` lỗi thời.
saas-common-ui local trong workspace (`saas-common-ui/package.json`) ghi version 0.1.13 trong khi FE dùng 0.1.38 từ registry -> bản local không phản ánh bản đang dùng. [ĐX]

### 2.3 Cấu trúc thư mục [ĐX]
- `src/app/(dashboard)/<page>/page.tsx`: 30 page (24 nghiệp vụ). `src/app/login/page.tsx` chỉ là stub `<>Login page</>` (đăng nhập thực hiện ở **portal**; `src/proxy.ts:6-13` redirect về `NEXT_PUBLIC_PORTAL_URL` nếu thiếu cookie `hcUserData`).
- `src/graphql/`: `client.graphql` (1649 dòng, 97 operation), `client.generated.ts` (10.7k dòng), `types.generated.ts` (5.8k), `client.ts` (Apollo link chain), `error.link.ts`, `menu-context.link.ts` (thêm header `x-menu-url`), `button-context.link.ts` (thêm `x-button-code`), `queries/*/index.ts` gom Document.
- `src/presentation/{atoms,molecules,organisms,templates,components}`: Atomic Design; `components/<feature>/` chứa dialog/modal theo màn hình (co-plan, line, realtime-shop-floor, holidayConfig, material-list...).
- `src/stores/*Store.ts` (zustand), `src/utils/hooks/*` (usePermission, useAllowAccessSite, useWebsocket, useExcelExport...), `src/constant/*` (button-codes, menu-mapping, userHelper).
- `__mocks__/` MSW handlers + `mock.types.generated.ts`; `__test__/app/` 2 file test.
- Quy tắc workspace: `.cursor/rules/saas-fe-styling.mdc` (Tailwind-only, không inline style), `saas-agent-discipline.mdc` (diff tối thiểu, không `map{A}To{B}`), `saas-monorepo-boundaries.mdc` (FE chỉ UI logic).

### 2.4 Auth/AuthZ phía FE [ĐX]
- Token JWT nằm trong cookie `token` (đọc bằng `document.cookie`, nên **không HttpOnly**) -> header `Authorization: Bearer` (`graphql/client.ts:25-45`). **`console.log('Auth Token:', token)` tại `graphql/client.ts:36`** in token ra console.
- Thông tin user/tenant: cookie `hcUserData` (JSON `co_cd`, `usr_name`, `usrid`), `UserHelper.getCoCd()` (`constant/userHelper.ts:67`) **fallback cứng `co_cd: 'SAMBU'`** (`:30`) khi không có cookie.
- Menu/button RBAC: `usePermission(menuId)` gọi `getUserMenuButtons`; từng nút bọc bằng `handlePermission(BTN_CODE.X)`; header `x-menu-url` (từ pathname + `menu-mapping.ts`) và `x-button-code` gửi kèm mọi request để BFF kiểm tra. `errorLink` redirect `/unauthorized` khi BFF trả FORBIDDEN với các message cụ thể (`error.link.ts:10-24`).
- `proxy.ts` phần kiểm tra menu đã **comment-out** (`:17-60`), chỉ còn check sự tồn tại cookie, không verify token.
- WebSocket: `utils/hooks/ws/useWebsocket.tsx:38-44` kết nối `io(NEXT_PUBLIC_BFF_URL, {auth: {userId: 'master', coCd: UserHelper.getCoCd()}})` (userId hard-code `'master'`), lắng nghe event `mes.line-monitoring`.

### 2.5 Trang FE <-> BFF op (từ `client.graphql` đối chiếu resolver) [ĐX]
Mọi op FE (94 root field) đều tồn tại ở BFF (script đối chiếu: "FE ops not in BFF: []").

| FE page (`src/app/(dashboard)/...`) | Op chính (BFF resolver dir) |
|---|---|
| `line-list`, `line-detail`, `line-map`, `box-management`, `holiday-config`(*) | line, linedetail, linemap, linehol, linepichis, pic, box |
| `co`, `codetail`, `co-planning`, `co-planning-calendar`, `co-planning-data` | customerorder, customeorderdetail, customerorderplan (11 op), lineplan |
| `sku-monitoring`, `sku-monitoring/[...slug]`, `bom-consumption` | skumonitoring, bom, bomconsumption |
| `inbound`, `outbound`, `outbound-detail` | inbound, outbound, outbounddetail |
| `material-list`, `material-detail` (= WMS Outbound list/detail) | warehouseoutbound, warehouseoutbounddetail |
| `inventory`, `inventory-by-material` | inventory, inventorybymaterial |
| `submission-history` | pdahist |
| `line-performance`, `line-performance-dashboard`, `execution-monitoring-dashboard`, `(dashboard)/page.tsx` | pdahist stats (getTargetStatistic/getActualByDate/getTotalOrdQty/getPdaHisByLineAndDate), getLinesMonitoring + websocket |
| `role-management` | role |
| `unauthorized`, `login`, `example`, `test`, `test/color`, `test/fontSize` | scaffolding/placeholder |
(*) `holiday-config` chạy **mock data**: `USE_MOCK_DATA = true` (`presentation/components/holidayConfig/hooks/mock-data.ts:9`) với 6 TODO "Remove mock when BE is working", dù BFF (`linehol.resolver.ts`) và domain (`domains/lineHoliday`) đã có và co-planning đang dùng `getLineHolidays`.

### 2.6 Test/CI/Deploy [ĐX]
- Test: 2 file (`__test__/app/page.test.tsx` 77 dòng, `testpage.test.tsx` 28 dòng), mẫu boilerplate (fixture `ACCOUNT_ENTITIES`, mutation `createUser`), commit cuối 2024-03-27 -> không phản ánh app hiện tại. `yarn test` chạy `--watch`.
- `.gitlab-ci.yml` include `deployment/.gitlab-ci-dev.yml` và `-uat.yml` (stage: build, deploy, clean). **Không có stage test/lint.** Image build bằng `deployment/Dockerfile.prod` (multi-stage, `USER node`, tini, HEALTHCHECK); `.env` sinh bằng `envsubst < env/.env.template`.
- `env/.env.dev|.env.local|.env.development` **được commit** trong git (`git ls-files env`), gồm URL nội bộ (không có secret rõ ràng ở các key đã xem).
- TODO/console: 11 TODO, 47 `console.*` trong `src` (không kể generated).

### 2.7 Trace 3 tính năng (FE -> BFF -> Domain)

**A. Line list (getLines / createLine)** [ĐX]
1. FE `src/app/(dashboard)/line-list/page.tsx:117-121` `useQuery(QueriesLine.query.listLine, {payload:{coCd: UserHelper.getCoCd(), ...}})`; op `Lines` ở `src/graphql/client.graphql:376`; Apollo link chain `graphql/client.ts:48-54` (errorLink -> menuContextLink -> buttonContextLink -> authLink -> httpLink, credentials include, header `apollo-require-preflight`).
2. BFF `saas-bff/src/presentations/mes/resolvers/line/line.resolver.ts:28-33` (`getLines`), `:35-45` (`createLine`) -> `LineService` (`domains/mes/services/line/domain.mes.service.line.service.ts:32`) -> `LineUsecaseService` (`domains/mes/usecases/line/domain.mes.usecase.line.service.ts:36`) -> gRPC client (`line.grpc.setup.ts`, `MES_GRPC_ENDPOINT` mặc định `0.0.0.0:50056`, package `app.mes.line.service.v1`), metadata tự gắn Bearer + `x-service-token` bởi `infrastructure/grpc/auto-metadata-grpc-client.factory.ts:25-45`.
3. Guards BFF: `GraphQLAuthGuard` (global, `app.module.ts:52-53`) + `MESPermissionGuard` (global `:56` **và** `@UseGuards(MESPermissionGuard)` ở `line.resolver.ts:19` => đăng ký kép).
4. Domain `saas-mes-domain/src/domains/line/domain.line.controller.ts:38` -> `domain.line.service.ts:84` (`getLines`) -> `infrastructure/postgresql/repositories/line.repository.ts:96` (TypeORM QueryBuilder, bảng `mes_line`, unique `(co_cd, line_code)` `line.entity.ts:20`). Trước đó `GrpcJwtGuard` + `UserContextInterceptor` mở transaction trên DataSource tenant.
5. Điểm lạ: `domain.line.service.ts:87-92` chạy `SELECT current_schema()` và `console.log('========== CURRENT SCHEMA ...')` ở mỗi lần `getLines` (debug còn sót).

**B. WMS Outbound (vật tư WMS -> MES) — nhánh `feature/SAAS-wms-outbound`** [ĐX]
1. Ghi nhận: WMS-bff/MRP-bff gọi `MesIntegrationWarehouseOutboundService.CallMesCreateWarehouseOutbound` (proto `saas-mes-domain/proto/app/mes/integration/v1/warehouse_outbound.proto`, load ở `helpers/setup.ts:71-73`) -> `MesIntegrationWarehouseOutboundController.callMesCreateWarehouseOutbound` (`domain.warehouseoutbound.integration.controller.ts:23-52`: gộp item theo `mtrlId` làm tròn 2 số lẻ, tạo `WarehouseOutboundEntity` trạng thái CONFIRMED) -> `domain.warehouseoutbound.service.ts` `createWarehouseOutbound` (chống trùng theo `(coCd, whObNo)`, ném "Warehouse outbound already exists" `:60`).
   - Lỗi trả về dạng `SagaResponse{success:false}` thay vì ném RPC exception; compensation `revertCreateWarehouseOutbound` xóa detail+header theo `txRef`.
2. Hiển thị: FE `material-list/page.tsx:110-123` (`GetWarehouseOutboundDocument`) -> BFF `warehouseoutbound.resolver.ts:37` (`getWarehouseOutbound`) -> `domains/mes/services/warehouseoutbound/...service.ts:30` -> domain `domain.warehouseoutbound.controller.ts:35` -> `warehouseOutbound.repository.ts:104 findWarehouseOutboundList` (QueryBuilder + raw `COUNT(*)` subquery, sort priority theo status).
3. Xác nhận: FE `components/material-list/ConfirmDialog.tsx` (`ConfirmWarehouseOutboundDocument`) -> BFF `confirmWarehouseOutbound` (`:47`, rule RBAC có trong map `mes-permission-map.ts:137`) -> domain `confirmWarehouseOutbound` (đặt `stsCd = CONFIRMED`). Lưu ý: bản ghi tạo qua integration **đã ở trạng thái CONFIRMED ngay** (`domain.warehouseoutbound.service.ts` set `stsCd: CONFIRMED`) nên bước confirm trên UI gần như không còn ý nghĩa với dữ liệu từ WMS [ĐX code; GĐ về ý định nghiệp vụ].
4. Chi tiết: `material-detail/page.tsx` -> `getOneWarehouseOutbound`/`getWarehouseOutboundDetail`/`updateWarehouseOutboundDetail` (2 op đầu **không có rule RBAC** trong map).

**C. CO Planning – Smart plan** [ĐX]
1. FE `co-planning/page.tsx:404` `useLazyQuery(GetSmartPlanDocument)`; gọi tại `:827` (`gettingSmartPlan`); op ở `client.graphql:1130`. Footer có TODO "ONLY SMART PLANNING FOR ONE PAGE" (`co-plan/footer-pagination.tsx:57`).
2. BFF `customerorderplan.resolver.ts:98-107` `getSmartPlan` -> `domains/mes/usecases/customerorderplan/domain.mes.usecase.customerorderplan.service.ts:82` (gRPC `app.mes.customerorderplan.service.v1`).
3. Domain `domain.customerOrderPlan.controller.ts:97` -> `domain.customerOrderPlan.service.ts:653 getSmartPlan` (validate số lượng/ship date/start date) -> `calculateSmartPlan:563` -> `calculateForwardPlanning:395` (xếp tuần tự các plan trên line, mỗi plan bắt đầu sau `endDate` plan trước +1 ngày, dùng `calEndDate` với `holidayMap/weekendMap` từ `lineHolidayRepository.getMappedLineHolidays`) hoặc `calculateBackwardPlanning:504` (lùi từ ship date/custom date). Service 1122 dòng, 11 op (create/update/delete/swap/recal/updateExecutionDate/getMaterialAvailability...).

**D. PDA submission -> realtime dashboard** [ĐX]
1. PDA/mobile đăng nhập `POST /rest/api/auth/mobile/login` (`saas-bff/.../auth/controllers/auth.controller.ts`, `@Public`) hoặc mutation `mobileLogin` (`auth.resolver.ts:20-27`) -> COM service.
2. Mutation `createPDAHist` (`pdahist.resolver.ts:33`; **không dùng bởi `client.graphql` của FE**, nên client là PDA/mobile app [GĐ]) -> usecase `domains/mes/usecases/pdahist/...service.ts:60` -> domain `domain.pdahist.controller.ts:46 createPdaHistory` -> `domain.pdahist.service.ts:100 create` (842 dòng) -> sau khi lưu gọi `lineService.sendingRealtimeLineMonitoring` (`domain.line.service.ts:289-339`) -> `redisService.publish(REDIS_CHANNEL_MES_LINE_MONITORING, ...)` (chỉ khi `ENABLE_REDIS==='true'`) -> BFF `redis-propagator.service.ts:33-62` subscribe -> `socketStateService.get(eventInfo.coCd)` emit -> FE `useWebsocket.tsx` event `mes.line-monitoring`.
3. **Payload realtime luôn có `coCd: 'SAMBU'`** (`saas-mes-domain/src/utils/socket.util.ts:1-4`) -> chỉ socket của tenant SAMBU nhận.

---------------------------------------------------------------------------------------------------

## 3. Repo: `saas-bff`

### 3.1 Git [ĐX]
Nhánh `develop` (mặc định); commit đầu 2024-01-29 "Init project", cuối 2026-05-26 (Bao Phan "Fix sync data Delivery Monitoring -> WMS Outbound"); 880 commit (2024: 552, 2025: 239, 2026: 89); top: hieu.nguyen 137, Nguyen Huu Hoang 57, Thanh Quach 51, Tran Hoang Truc 47, Dai Ho 44, Nam Nguyen Ngoc 42; 91 remote branch (feat/mes/*, feat/lgs/*, feat/duanla/*bravo*...). Working tree sạch.

### 3.2 Tech stack [ĐX]
NestJS 10 (resolved 10.4.22; có thêm `@nestjs/core` 9.4.3 transitive), `@nestjs/graphql` 12.2.2 + `@nestjs/apollo` 12 + `@apollo/server` 4.13.0 (code-first, `autoSchemaFile`, `sortSchema`), `@nestjs/microservices` (gRPC, `@grpc/grpc-js` 1.14.4), `@nestjs/platform-socket.io` + `@nestjs/websockets` (socket.io 4.7.5 cố định bằng resolutions), ioredis ^5 (qua `@clv-factory-saas/saas-protobuf` 0.1.78 cung cấp `RedisService`), `@clv-factory-com/factory-com-protobuf` 0.8.72 (auth/permission/menu/company/language/upload), `jsonwebtoken` (RS256), class-validator/class-transformer, TypeORM 0.3.30 + pg (**không dùng**, xem 3.6), Jest 29 + ts-jest/@swc/jest, ESLint 8 + Prettier, husky. `@faker-js/faker` ở dependencies nhưng không import.

### 3.3 Cấu trúc [ĐX]
- `src/main.ts`: prefix REST `rest`, cookie-parser, body 50mb, CORS theo env `CORS_ALLOWED_ORIGINS` (rỗng = reflect mọi origin), ValidationPipe whitelist+transform, port `PORT||9095`, socket adapter khi `ENABLE_WS`.
- `src/app.module.ts`: `APP_GUARD` = `GraphQLAuthGuard` rồi `MESPermissionGuard`; `onModuleInit` monkey-patch `ClientGrpc.prototype.getService` để tự gắn metadata (`:60-98`).
- `src/auth/`: `jwt-auth.service.ts` (verify RS256 bằng `JWT_PUBLIC_KEY`), `graphql-auth.guard.ts` (Bearer hoặc cookie `token`; `@Public()` bypass), `auth.middleware.ts` (có `console.log`).
- `src/presentations/{mes,logistics,com,auth}/`: `resolvers/<x>/<x>.resolver.ts` + `<x>.recipe.ts` (ObjectType/InputType + class-validator), `controllers/` (REST). 
- `src/domains/{mes,logistics,auth,com}/{services,usecases}/`: service -> usecase (gRPC client wrapper `BaseGrpcUsecase`). Pattern 3 lớp (resolver -> service -> usecase) chủ yếu chỉ chuyển tiếp.
- `src/infrastructure/{graphql,grpc,websocket,redis,context,interceptors,postgresql,configuration}`.
- `src/utils/permission/{mes-permission-map.ts,mes-permission.guard.ts}`.
- `graphql.schema.gql` 4718 dòng (commit trong repo, sinh tự động).

### 3.4 Auth/AuthZ & tenant [ĐX]
- AuthN: JWT RS256 (COM ký). `GraphQLAuthGuard` global (`graphql-auth.guard.ts:20-55`), `request.user = payload` (có `usrId`, `usrCoCd`). Chỉ `mobileLogin` (mutation + REST) là `@Public`.
- Chuyển token xuống domain: `GraphQLContextInterceptor` -> `AsyncLocalStorage` (`infrastructure/context/request-context.ts`) -> factory gắn `authorization: Bearer <token user>` + `x-service-token: INTERNAL_SERVICE_TOKEN` (`auto-metadata-grpc-client.factory.ts:25-45`). Tenant do domain tự lấy từ JWT, BFF không tự chọn tenant.
- RBAC: `MESPermissionGuard` (`mes-permission.guard.ts`) lấy `fieldName` -> `MESPermissionMap` (74 key) -> bắt buộc header/arg `x-menu-url|menuUrl|url` và (nếu `requireButton`) `x-button-code` -> gọi COM `PermissionService.checkUserPermission` (không cache; mỗi op 1-2 lần gRPC vì guard đăng ký kép).
  - **Fail-open**: `if (!user) return true` (`:20`), `if (!rule) return true` (`:26`). Thống kê (script đối chiếu): MES 119 op, **46 không có rule (31 mutation)**: `bulk{Create,Update,Delete}{Bom,Category,Customer,CustomerOrder,Material,Product}`, `createPDAHist`, `createPackingConfirm`, `createPic`, `deletePic`, `createLocationCode`, `deleteLocationCode`, `updateEmployeePresent`, `updateExecutionDate`, `updateInventoryByMaterial`, `upsertOutbound`, `createWarehouseOutbound`, `createLinePicHis`, `createUser`... Logistics 68 op, COM 14, auth 2: **không có rule nào** (map chỉ cho MES). Một key trong map không khớp op nào: `exportCustomerOrderPlan`.
  - `x-menu-url`/`x-button-code` do **client** gửi; guard chỉ kiểm tra quyền của chính cặp (url, button) client khai báo, không ràng buộc op với menu -> user có quyền một nút bất kỳ có thể gọi op khác nếu khai báo cặp đó [GĐ về khả năng khai thác; ĐX về cách guard đọc header].
- Multi-tenant: payload GraphQL nhận `coCd` do client truyền (vd `LinesRecipeInput.coCd`, `line.recipe.ts`), chỉ module `role` dùng `@CurrentUser()` để lấy `usrCoCd` (`role.resolver.ts:42`); grep `CurrentUser` trong `presentations/mes` chỉ 1 resolver. Cô lập thật nằm ở domain (DB theo JWT).
- WebSocket: `socket-state.adapter.ts:34-40` lấy `userId`, `coCd` từ `handshake.auth` **không verify JWT**; `websocket.auth.ts` chỉ kiểm tra `coCd` tồn tại; đồng thời `console.log` toàn bộ handshake.auth (`:31-36`). Vì thế client tự khai `coCd` -> nhận realtime của tenant đó (hiện chỉ SAMBU có dữ liệu).
- GraphQL: `playground:false`, introspection chỉ khi không production (`graphql.module.ts`), CSRF prevention bật (header `Apollo-Require-Preflight`/`X-Requested-With`), `cors` cứng localhost.saas:8000/8002 trong module GraphQL (mâu thuẫn với `enableCors` ở main.ts - [GĐ] không xác định cái nào thắng).

### 3.5 Giao tiếp [ĐX]
- Client -> BFF: GraphQL `/graphql`, REST prefix `/rest` (auth mobile, upload file COM, bomconsumption/customerorder... controllers, `redis` test), socket.io.
- BFF -> services (gRPC, plaintext, không cấu hình credentials): MES `MES_GRPC_ENDPOINT` (:50056), MRP `MRP_GRPC_ENDPOINT` (:50054; material/category/product/customer + CO gateway), LGS `LGS_GRPC_ENDPOINT` (:50057), COM `COM_GRPC_ENDPOINT`. README liệt kê thiếu `MRP_GRPC_ENDPOINT`, `INTERNAL_SERVICE_TOKEN`, `CORS_ALLOWED_ORIGINS` (README lỗi thời).
- Proto: package npm riêng `@clv-factory-saas/saas-protobuf` (repo `saas-protobuf`, v0.1.77 trong domain, 0.1.78 trong BFF -> lệch phiên bản) + `@clv-factory-com/factory-com-protobuf`.
- Redis: subscribe `REDIS_CHANNEL_MES_LINE_MONITORING` (xem 2.7-D); `RedisController POST /rest/redis` (`presentations/redis/redis.controller.ts`) publish dữ liệu tùy ý lên channel realtime và `console.log` body (endpoint test để lại, được bảo vệ chỉ bởi auth JWT).

### 3.6 Database [ĐX]
Có `src/infrastructure/postgresql/{entities(user,role,post,pdahist),migrations(1 file 1705596019362),repositories}` và `RepositoriesModule`, nhưng **`RepositoriesModule` không được import ở bất kỳ module nào** (grep) -> lớp persistence của BFF là code chết; BFF là stateless (trừ Redis).

### 3.7 Danh sách op BFF [ĐX]
- MES (119 op; 31 không có trên `client.graphql` của FE): bom (5), bomconsumption (4), box (3), category (3), customeorderdetail (7), customer (4), customerorder (4), customerorderdest (1), customerorderplan (11), hr (1), inbound (3), inventory (1), inventorybymaterial (1), line (6), linedetail (10), linehol (5), linemap (3), linepichis (2), lineplan (4), material (3), outbound (4), outbounddetail (2), pdahist (9), pic (3), product (3), role (4), skumonitoring (5), user (2), warehouseoutbound (4), warehouseoutbounddetail (2).
- Op không FE dùng: nhóm `bulk*` master data (proxy sang MRP), `createPDAHist/createPackingConfirm/getPDAHisByBox` (PDA), `createWarehouseOutbound`, `upsertOutbound`, `getRequest` (hr), `testPushNotification`, `createUser/users`.
- Logistics 68 op (export booking/customs declaration/payment/shipment plan/BOM update/customer order; import booking/purchasing/inbound oversea/material) phục vụ `saas-lgs-fe` (ngoài phạm vi chi tiết).
- COM 14 op (company, language, menu/button theo role/company/user, upload/download file), auth 2 (`mobileLogin`, `getUsers`).

### 3.8 Test/CI/Deploy [ĐX]
- 40 file test (`test/**/*.test.ts` + `src/domains/__tests__/auth.service.spec.ts`), chủ yếu `*.resolver.test.ts` + `*.recipe.test.ts` cho MES (line, bom, box, category, customer, customerorder, customerorderdetail, customerorderplan, linedetail, linemap, material, pdahist, product, skumonitoring, warehouseoutbound(+detail)), + logistics material. Không có test cho guard/permission/auth/websocket/redis/inbound/outbound/inventory/role/pic. Jest dùng `@swc/jest` (`test/jest.config.js`). Chưa chạy được vì chưa cài deps [chưa kiểm chứng pass/fail].
- CI: `.gitlab-ci.yml` -> `deployment/.gitlab-ci-{dev,uat}.yml`; Dockerfile.prod giống domain (multi-stage, tini, `USER node`, healthcheck dùng HTTP `wget :PORT`). Không stage test/lint.
- 17 `console.*`, 0 TODO.

---------------------------------------------------------------------------------------------------

## 4. Repo: `saas-mes-domain`

### 4.1 Git [ĐX]
Nhánh `develop`; commit đầu 2024-01-29 "Initial commit" (NguyenAnhNha), cuối 2026-05-26 ("sync data WMS to MES", Thanh Nguyen Danh); 1118 commit (2024: 691, 2025: 359, 2026: 68); top: hieu.nguyen 181, Nguyen Huu Hoang 107, Thanh Quach 95, Tran Hoang Truc 84, Mtn-K 56, CLV\khang.duong 53. 72+ remote branch (feat/mes/*, nhiều ticket). Mốc: 2025-12-24 "[MES] Using schema for each request (Multi tenant)", 2026-02-23 "Tenant per Database", 2026-05-04 "Saga Pattern MES" (xóa thư mục migrations).

### 4.2 Tech stack [ĐX]
NestJS 10.4.22 gRPC **microservice thuần** (không HTTP; `NestFactory.createMicroservice`, `main.ts:8-12`), `@nestjs/microservices` + `@grpc/grpc-js` 1.14.3, TypeORM 0.3.29 + `pg` (raw SQL + QueryBuilder), `@nestjs/schedule` (1 cron), `@nestjs/jwt` 11 (verify RS256), `@clv-factory-saas/saas-protobuf` 0.1.77 (gRPC stubs + Redis service), exceljs, date-fns, dayjs, lodash, class-validator/transformer, Jest 29 + ts-jest (`test/jest-e2e.json`, regex `.test.ts$`).
Khai báo nhưng không import trong `src`: `@nestjs/graphql`, `@nestjs/apollo`, `@apollo/server`, `graphql`, `socket.io`, `sequelize`, `@faker-js/faker` (dependency thừa). `lru-cache` được import (`tenant-datasource.manager.ts:3`) nhưng **không khai báo trong package.json** (phụ thuộc bắc cầu).

### 4.3 Cấu trúc [ĐX]
- `src/main.ts`: gRPC server `0.0.0.0:${PORT||50056}` (cấu hình package/proto ở `src/helpers/setup.ts`, 29 package + 62 proto), global `GrpcJwtGuard`, `ValidationPipe`, `UserContextInterceptor`.
- `src/domains/<x>/domain.<x>.{controller,service,dto,module}.ts`: 30 module nghiệp vụ (~15.6k dòng); file lớn nhất `customerOrderPlan.service.ts` 1122, `pdahist.service.ts` 842, `skumonitoring.service+dto` ~1300, `bom.service` 519, `outbound.service` 481, `linedetail.service` 493.
- `src/domains/connectServices/{mrp,logistic}/usecases/*`: gRPC client sang MRP/LGS (có `createServiceTokenGrpcClient` timeout 10s `infrastructure/grpc/with-service-token.factory.ts:12-14`).
- `src/infrastructure/{tenant,guards,interceptors,postgresql(entities,repositories,subscribers,datasource,pagination),grpc,configuration,decorators,interface}`; `src/utils/{user-context.ts (AsyncLocalStorage), extract-user-context.ts, schema.util.ts, date.util, socket.util}`.
- `proto/app/mes/integration/v1/{customer_order,warehouse_outbound}.proto` (proto cục bộ, các proto còn lại lấy từ package `saas-protobuf`).
- Tổng ~31.6k dòng TS trong `src`. `docs/TYPEORM.md` chỉ là link tham khảo.

### 4.4 Auth/AuthZ & multi-tenant [ĐX]
- `GrpcJwtGuard` (`infrastructure/guards/grpc-jwt.guard.ts`): verify JWT RS256 (`JwtModule` public key, `app.module.ts:46-49`); hoặc chấp nhận **service call** nếu `x-service-token` khớp `INTERNAL_SERVICE_TOKEN` (so sánh `timingSafeEqual`). Nếu token user verify lỗi nhưng service token đúng -> cho qua (`:55-60`), và khi đó `UserContextInterceptor` lấy user bằng `extractUserContext(metadata, false)` = **jwt.decode không verify** (`user-context.interceptor.ts:164`, `utils/extract-user-context.ts:26`) -> tenant tin vào token chưa xác thực (chỉ khả dụng cho caller nắm service token) [ĐX code].
- `UserContextInterceptor` (`:66-125`): lấy `usrCoCd` -> chuẩn hóa `/^[a-z0-9_]+$/` (chống injection tên DB), `TenantDataSourceManager.getDataSource(tenant)` -> `queryRunner.startTransaction()` **cho mỗi RPC** -> `UserContextStorage.run({manager, usrId, usrCoCd, bearerToken})`; commit/rollback sau handler. Các repository luôn dùng `UserContextStorage.getManager()` (`abstract.repository.ts:35-41`).
- `TenantDataSourceManager`: DataSource riêng `database: saas_<tenant>`, `schema: <tenant>`, `extra.max = 3`, `logging: true`, LRU tối đa 30 tenant/10 phút idle, retry 2 lần (`tenant-datasource.manager.ts`). Không gắn `AuditSubscriber`, không gắn `SnakeNamingStrategy`.
- `schema.util.ts` ánh xạ CLT/CLV -> schema `public`, nhưng `UserContextInterceptor` không dùng hàm này (chỉ dùng fallback decode) -> hai quy ước tenant không nhất quán [ĐX].
- Không có kiểm tra phân quyền nghiệp vụ trong domain (RBAC chỉ ở BFF). Domain chỉ có 4 chỗ nhắc `usrCoCd/getCurrentCoCd`; filter `coCd` đến từ payload.

### 4.5 Giao tiếp [ĐX]
- gRPC server: toàn bộ API (BFF/WMS-bff/MRP-bff gọi). Controller dùng decorator `*ServiceControllerMethods()` sinh từ proto. Domain controllers có 21 service (Bom, BomConsumption, Box, CustomerOrderDest, CustomerOrderDetail, CustomerOrderPlan, Inbound, InventoryByMaterial, InventoryProto, LineDetail, LineHol, LineMap, LinePicHis, LinePlan, Line, MesIntegrationWarehouseOutbound, OutboundDetail, Outbound, PDAHistory, Pic, Role, SkuMonitoring, WarehouseOutboundDetails, WarehouseOutbound + customerorder/customer thủ công).
  - **Không có controller** cho Category/Material/Product/Customer(master)/payment User dù `helpers/setup.ts` load proto của chúng; BFF các op đó gọi thẳng MRP (hoặc `app.payment.user.service.v1` ở MES endpoint -> `createUser/users` không có handler) [ĐX: grep `ControllerMethods`; usecase BFF `material/category/product/customer` dùng `MRP_GRPC_ENDPOINT`].
- Client gRPC ra ngoài: MRP (:50054), LGS (:50057) — `*.grpc.setup.ts`.
- Message broker: **Redis pub/sub** (không Kafka/RabbitMQ). Publish tại `domain.line.service.ts:329` (chỉ khi `ENABLE_REDIS==='true'`). `socket.io` không dùng trong domain.
- REST: không có (decorator `@Post/@Get` trong controller chỉ là chú thích, không có HTTP server).
- Env (template): `DB_*`, `INTERNAL_SERVICE_TOKEN`, `JWT_PUBLIC_KEY`, `LGS_GRPC_ENDPOINT`, `MRP_GRPC_ENDPOINT`, `PORT`, `REDIS_*`, `ENABLE_REDIS/WS`, `SYSTEM_USER_ID` (`env/.env.template`). `env/.env.dev` và `.env.local` bị commit (có host/username DB nội bộ; không thấy DB_PASSWORD).

### 4.6 Database [ĐX]
- Engine: PostgreSQL (`pg`), TypeORM 0.3, `synchronize:false`, `logging:true` (log mọi query ở tenant DS).
- Entity (25 class đăng ký tại `entities/index.ts`): Role, CompanyModel, CustomerModel (model đọc), CustomerOrderDetail, CustomerOrderDest, CustomerOrderPlan, Line, Floor, PDAHist, Inbound, Outbound, OutboundDetail, Employee, WarehouseOutbound(+Detail), LinePlan, ComApi, Bom, BomDetail, LineMap, LineMapHist, Box, LineHoliday, Pic, LinePicHis. Tên bảng viết tắt kiểu legacy (`mes_cust_ord_dtl`, `mes_pda_his`, `mes_wh_ob`... xem `entities/constants.ts:3-30`; 26 hằng `TABLE_*`).
- Constraint: 10 `@Unique` (vd `(co_cd, line_code)`, `(co_cd, ord_no, sku_id)`, `(wh_ob_id, mtrl_id)`, `(sku_id, ord_no, ob_id)`), 26 quan hệ `@ManyToOne/@OneToMany/@OneToOne`, **0 `@Index`** (chỉ index ngầm của PK/unique).
- Truy vấn: 117 `createQueryBuilder`, 17 `.query(` raw, 3 chỗ lock (pessimistic). Raw SQL có nội suy chuỗi từ giá trị số lấy từ DB (`domain.outbound.service.ts:376-391`); `SET search_path TO ${schema}` ở cron (`linemaphist.service.ts:123`) với schema lấy từ `information_schema`.
- **Migration: không có thư mục `src/infrastructure/postgresql/migrations`** (đã xóa trong commit "Saga Pattern MES" 2026-05-04, trước đó có `1705596019362-migration.ts`, `1713507961355-CustomerOrderDetailSync.ts`). Script `yarn migration:*`/`dbm:add` và `sh/*.sh` tham chiếu `app-datasource` (DB_NAME chính) còn tồn tại nhưng không còn migration; DDL cho từng DB tenant `saas_<tenant>` **không thấy trong repo** -> [Thiếu thông tin: ai/tool nào tạo schema?].
- Race condition: sinh `obNo` đọc bản ghi cuối rồi +1 (`domain.outbound.service.ts:343-361`), comment nói "pessimistic locking" nhưng không có lock; không thấy unique `ob_no` -> có thể trùng khi đồng thời [ĐX code; GĐ về hậu quả].
- Dead code: `RepositoriesModule.forRoot` (TypeOrmModule root, `AuditSubscriber`) **không được import ở đâu** -> `AuditSubscriber` không chạy (các service tự gán `creUsrId/updUsrId`); `@Optional() DataSource` trong `LineMapHistService` luôn `undefined` vì không có provider `DataSource` => `@Cron('00 00 * * *') storingHistoricalLineMap()` thoát ngay (`domain.linemaphist.service.ts:35,91-96`) -> **job lưu lịch sử line-map hằng đêm không chạy** (suy từ grep, chưa chạy runtime). Hơn nữa logic cron duyệt schema trong DB chính, trái mô hình tenant-per-DB mới.

### 4.7 Module nghiệp vụ domain (đã đọc controller/service) [ĐX]
line (CRUD + monitoring + realtime), linedetail (employee, location code, import/export Excel, present), linemap (+hist), lineHoliday, lineplan, linepichis/pic, customerorder/customerorderdetail/customerorderdest, customerOrderPlan (planning), skumonitoring, bom/bomconsumption (with/without BOM), box, inbound/outbound/outbounddetail (product), warehouseoutbound/warehouseoutbounddetail (+integration saga), pdahist, inventory/inventorybymaterial, role. Có file helper Excel (`inbound/exportInboundHelper.ts` 343, `outbounddetail/helper.ts` 307).

### 4.8 Test/CI/Deploy [ĐX]
- 32 file test (`test/domains/**`), dto/service/controller. Thư mục test có `category`, `material`, `box...` nhưng **`src/domains/category` và `src/domains/material` không tồn tại** (test import `@/domains/material/domain.material.service` -> không biên dịch được) -> test stale. Không test cho: bomconsumption, connectServices, customer, customerorderdest, error, inbound, inventorybymaterial, lineHoliday, linepichis, lineplan, outbound, outbounddetail, pic, role, **warehouseoutbound/(integration)**, warehouseoutbounddetail, tenant/guard/interceptor. Không test nào dùng `UserContextStorage` (kiến trúc tenant mới chưa có test). Commit cuối vào `test/`: 2026-03-25.
- CI/CD: giống FE (`.gitlab-ci.yml` -> dev/uat, build trên MR đích `develop`/`uat`, deploy khi push; `docker run --memory=2g --cpus=1.0`, `--restart always`). Job `cleanup-*` chạy `docker system prune -a --volumes -f` ("nuke all unused cache") trên runner dùng chung (`deployment/.gitlab-ci-dev.yml`, cleanup-dev). Không stage test/lint.
- `Dockerfile` (gốc) là bản cũ: truyền `SAAS_PROTO_PAT_TOKEN` thành `ENV` (lưu token trong layer image) và chạy `yarn lint` (`--fix`); CI dùng `deployment/Dockerfile.{dev,prod}` (prod multi-stage, `USER node`). `Dockerfile.dev` dùng bản cũ không multi-stage [ĐX].
- Debug còn lại: 23 `console.*`, 2 TODO (`outbound.service.ts:377`, `customerOrderDetail.repository.ts:841`).

---------------------------------------------------------------------------------------------------

## 5. Trùng lặp giữa các BFF (phát hiện ngoài phạm vi nhưng liên quan) [ĐX]
- `saas-wms-bff/src/{domains,presentations}/mes/` và `saas-mrp-bff/.../mes/` là **bản sao phân kỳ** của lớp MES trong saas-bff (`diff -rq` số dòng khác biệt: `presentations/mes` so với wms-bff = 86, so với mrp-bff = 23; `domains/mes` so với mrp-bff = 12; so với wms-bff có file `.interface.ts`/`.service.ts` khác nhau, chưa đếm đủ). Mỗi bản có 124 file import `index.app.mes.*`. Đây là "controlled duplication" theo `.cursor/rules/saas-monorepo-boundaries.mdc` (cho phép copy giữa repo) nhưng rủi ro lệch hành vi.
- Cùng tồn tại `draft/saas-mrp-bff` (bản nháp trùng nội dung integration).

## 6. Rủi ro & chất lượng (tổng hợp, xếp theo mức độ)

| # | Mức | Phát hiện | Bằng chứng |
|---|---|---|---|
| 1 | Cao | RBAC fail-open: 46/119 op MES (31 mutation) không có rule; Logistics/COM/auth 0 rule; chỉ cần JWT hợp lệ | `mes-permission.guard.ts:20,26`; script đối chiếu map vs resolver |
| 2 | Cao | WebSocket tin `userId/coCd` client gửi, không verify JWT; FE gửi `userId:'master'` | `socket-state.adapter.ts:34-40`; `useWebsocket.tsx:41` |
| 3 | Cao | Token JWT in ra console + cookie không HttpOnly | `saas-mes-fe/src/graphql/client.ts:36` |
| 4 | Cao | Hard-code tenant `SAMBU`: realtime payload, FE fallback co_cd | `socket.util.ts:2`, `userHelper.ts:30` (+ legacy Java chỉ push MES cho SAMBU) |
| 5 | Cao | Pool `max: 3` mỗi tenant + transaction giữ connection suốt RPC (kể cả khi gọi MRP/LGS, timeout 10s) | `tenant-datasource.manager.ts:56-58`, `user-context.interceptor.ts:84-125`, `with-service-token.factory.ts:12-14` |
| 6 | Trung bình | Không có migration/DDL trong repo cho DB tenant | find migrations = rỗng; commit "Saga Pattern MES" |
| 7 | Trung bình | Cron lịch sử line-map không chạy (không có provider DataSource), AuditSubscriber không đăng ký | `domain.linemaphist.service.ts:35,95`; grep `RepositoriesModule` |
| 8 | Trung bình | Saga integration: MES-side `revert` có nhưng caller (WMS/MRP-bff) chỉ gọi best-effort + log (`com_api`), có thể lệch dữ liệu WMS/MRP vs MES; saga CO (`customer_order.proto`) chưa có handler | `delivery.resolver.ts:272-292`, `out-bound-detail.resolver.ts:49,84`; grep |
| 9 | Trung bình | `coCd` từ client không đối chiếu JWT (legacy filter) | `line.recipe.ts` input; `domain.line.service.ts:getLines` |
| 10 | Trung bình | Chế độ tin cậy `x-service-token` -> decode JWT không verify | `grpc-jwt.guard.ts:55-67`, `user-context.interceptor.ts:164` |
| 11 | Trung bình | gRPC không TLS (không có credentials trong config) | `helpers/setup.ts`, `*.grpc.setup.ts` |
| 12 | Trung bình | Test: FE boilerplate cũ (2 file), domain có test stale (category/material), BFF không test guard; CI không chạy test/lint | xem 2.6/3.8/4.8 |
| 13 | Thấp | Debug/console: FE 47, domain 23, BFF 17; `getLines` chạy `SELECT current_schema()` mỗi lần; `redis.controller` test endpoint | - |
| 14 | Thấp | Dead/duplicate: BFF persistence layer, domain deps thừa (graphql/apollo/socket.io/sequelize/faker), resolver `user/hr/testPushNotification`, FE `example/test` pages, `USE_MOCK_DATA=true` ở holiday-config, guard đăng ký kép (2 lần gọi COM/permission-check) | grep |
| 15 | Thấp | Env `.env.dev/.env.local` bị commit; README thiếu biến mới; `.nvmrc` v18 lỗi thời; lệch version protobuf (0.1.77 vs 0.1.78) | git ls-files; package.json |
| 16 | Thấp | Cleanup CI `docker system prune -a --volumes -f` trên runner dùng chung | `.gitlab-ci-dev.yml` cleanup-dev |
| 17 | Thấp | Sinh `obNo` không lock; raw SQL nối chuỗi số | `domain.outbound.service.ts:343-391` |

## 7. Bản đồ module đầu-cuối (FE page <-> BFF resolver <-> domain service)

| Nghiệp vụ | FE page | BFF resolver (ops) | Domain module / bảng chính | Ghi chú |
|---|---|---|---|---|
| Line | line-list | line (getLines, create/update/deleteLine, getLinesMonitoring, testPushNotification) | `domains/line`, `mes_line` | |
| Line detail/employee/location | line-detail | linedetail (10) | `domains/linedetail`, `mes_empe`, `mes_line_map` | import Excel `uploadLineDetail` |
| Line map | line-map | linemap (3) | `domains/linemap`, `linemaphist`, `mes_line_map(_rpt)` | cron lưu lịch sử không chạy |
| Holiday | holiday-config | linehol (5) | `domains/lineHoliday`, `mes_line_hol` | FE đang mock |
| PIC | (trong line) | pic (3), linepichis (2) | `domains/pic`, `linepichis` | op `createPic` không có RBAC |
| CO | co, codetail | customerorder (4), customeorderdetail (7), customerorderdest (1) | `domains/customerorder*`, `mes_cust_ord_dtl/dest` | master từ MRP |
| CO planning | co-planning(+calendar,+data) | customerorderplan (11), lineplan (4) | `domains/customerOrderPlan`, `lineplan`, `mes_cust_ord_pln`, `mes_line_pln` | thuật toán forward/backward |
| SKU monitoring | sku-monitoring | skumonitoring (5) | `domains/skumonitoring` | sync BOM từ MRP |
| BOM consumption | bom-consumption | bomconsumption (4), bom (5) | `domains/bom`, `bomconsumption`, `mes_bom*` | |
| Box | box-management | box (3) | `domains/box`, `mes_bx` | |
| Inbound/Outbound product | inbound, outbound, outbound-detail | inbound (3), outbound (4), outbounddetail (2) | `domains/inbound|outbound|outbounddetail`, `mes_ib_prod/mes_ob_prod(_dtl)` | gọi LGS đang tắt |
| WMS outbound (vật tư) | material-list, material-detail | warehouseoutbound (4), warehouseoutbounddetail (2) | `domains/warehouseoutbound(+detail)`, `mes_wh_ob(_dtl)` | nhận qua saga gRPC |
| Inventory | inventory, inventory-by-material | inventory (1), inventorybymaterial (1) | `domains/inventory`, `inventorybymaterial` | tiến độ WMS/MES % từ MRP |
| PDA history + dashboard | submission-history, line-performance(-dashboard), execution-monitoring-dashboard, home | pdahist (9) | `domains/pdahist`, `mes_pda_his` | Redis -> socket.io |
| Role | role-management | role (4) | `domains/role`, `mes_role` | + RBAC thật ở COM |
| Master data proxy | (không có page MES riêng) | bom/category/customer/customerorder/material/product `bulk*` (18) | gọi MRP `MRP_GRPC_ENDPOINT` | không có handler ở domain MES |
| Auth/Company/Menu/Language/Upload | login (portal), sidebar, i18n | com (14), auth (2) | gọi COM | |

## 8. Điểm thiếu thông tin / câu hỏi mở
1. DDL/provisioning DB tenant `saas_<tenant>` (schema, bảng, index) do công cụ nào tạo sau khi xóa migration? (không có trong 3 repo).
2. Client của `createPDAHist/createPackingConfirm/mobileLogin`: app PDA/mobile nằm repo nào? (không có trong workspace MES).
3. Caller nào hiện thực saga CO (`customer_order.proto`) và có revert tự động cho warehouse outbound không (MRP/WMS service)?
4. UAT/PROD thực tế dùng tenant nào ngoài `SAMBU`; realtime có đang bị giới hạn SAMBU không?
5. Hai cấu hình CORS (main.ts vs GraphQL module) cái nào hiệu lực; nginx có thêm gì không?
6. Test hiện tại pass hay fail (chưa chạy, chưa cài deps); có chạy ở đâu ngoài CI không?
7. Có gateway/LB đứng trước gRPC để mã hóa (mTLS/service mesh)?
8. Vì sao BFF đồng thời gọi MES domain và MRP cho cùng nhóm (customerorder)? ranh giới sở hữu dữ liệu CO giữa MRP và MES.

## 9. Phương pháp
Đọc trực tiếp: package.json/yarn.lock, app.module/main, guard/interceptor/tenant manager, resolver/service/usecase/controller/repository của các luồng line/warehouse outbound/CO planning/PDA, entity constants, CI/Docker, tài liệu `docs/` và `.cursor/rules`. Thống kê bằng `grep`, `find`, `git log/shortlog/rev-list`, và script đối chiếu op FE/BFF/permission-map (scratchpad `ops.py`, `perm.py`). Không chạy ứng dụng/test, không sửa file nào trong `SAAS_Internal`.
