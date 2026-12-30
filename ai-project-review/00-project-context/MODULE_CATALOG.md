# MODULE_CATALOG — Danh mục module và tính năng

> Giai đoạn 00 — Ngữ cảnh dự án. Nhãn: **[ĐX]** đã xác minh bằng code (file/dòng/lệnh), **[GĐ]** suy luận.
> "Đủ 3 tầng" = FE có operation GraphQL thật + BFF có resolver + service có rpc tương ứng. Trạng thái được đối chiếu bằng script/grep của audit, không suy từ tên file.
> Đường dẫn tính từ `d:\HoangHao\CLV\SAAS_Internal\`. Ngày audit 2026-11-28. Chi tiết và số dòng gốc: thư mục `_evidence/` (notes từng mảng).
> Lưu ý: số dòng trong mô tả là của working tree lúc audit.

## 0. Bản đồ module theo phân hệ

| Phân hệ | FE | BFF | Service | Quy mô |
|---|---|---|---|---|
| MRP (Material Requirement Planning) | `saas-mrp-fe` | `saas-mrp-bff` | `saas-mrp-service` | 71 page, 287 op, 303/342 rpc |
| WMS (Warehouse) | `saas-wms-fe` | `saas-wms-bff` | `saas-wms-service` | ~20 route, 188 op WMS, ~168 `@GrpcMethod` |
| MES (Manufacturing Execution) | `saas-mes-fe` | `saas-bff` (119 op MES) | `saas-mes-domain` | 32 page, ~30 module |
| LGS (Logistics xuất/nhập khẩu) | `saas-lgs-fe` | `saas-bff` (68 op LGS) | `saas-lgs-service` | 21 page, 14 entity |
| COM (Common: identity/tenant/menu) | `COM/factory-com-frontend` | `COM/factory-com-bff` (63 op) | `COM/factory-com-backend-service` | 19 module backend |
| Portal | `saas-portal` | (COM BFF) | — | login + launcher |
| SEOYOUNG (khách hàng) | `saas-sy-fe` | `saas-sy-bff` (+ `saas-sy-api` REST) | `saas-sy-service` | fork từ MES; 6 trang có code thật |
| Dùng chung | `saas-common-ui` (UI), `saas-protobuf`/`factory-com-protobuf` (contract) | | | |

---

## 1. MRP

### 1.1 Nhóm trang (70 trang nghiệp vụ + 1 dashboard placeholder) [ĐX]
Số trong ngoặc: số dòng `page.tsx`; số op GraphQL. Mọi trang trừ nhóm legacy đều có ≥1 op typed tồn tại ở BFF và rpc ở service, **trừ các ghi chú bên dưới**.

| Nhóm (route) | Trang | Tính năng chính | Ghi chú đối chiếu |
|---|---|---|---|
| `management` | MGT-COM-01 (293;8), MGT-COM-03 (475;5), MGT-LOC-01 (277;2), MGT-MAT-01 (128;4), MGT-MAT-02 (541;15) | Đối tác (partner), cây Category, Location, Material (vật tư), Supplier. MAT-02 gộp 2 trang Webix, modal 908 dòng | |
| `product-bom` | MGT-PRO-01 (853;13), MGT-PRO-02 (479;6) | Đăng ký BOM, danh sách sản phẩm | |
| `customer-order` | MGT-ORD-01 (857;11), -02 (342;1), -03 (362;2), -04 (491;4), -05 (564;6), -16 (285;4) | Nhập/lưu Customer Order (CO), danh sách CO, đổi trạng thái (saga), kế hoạch giao (plan shipment) | ORD-01: **Export BOM / Export Template Import CO gọi rpc service chưa implement** (`ExportExcelBOM`, `ExportTemplateImportCo`) → UNIMPLEMENTED khi bấm [ĐX] |
| `purchasing` | MGT-ORD-07 (533;6), -08 (483;6), -12 (705;6), -13 (513;3), MGT-PUR-01 (891;8), MGT-PUR-02 (497;4) | PO creation/planning, Purchasing (lưu/duyệt PO, tính stock plan), PO receipt | Có saga `PO_SAVE` (step `LGS_PUSH_PO`), `PO_UPDATE_QTY`, `PO_ADJUST_DEDICATE` |
| `consumption` | MGT-ORD-06 (405;3), -09 (458;5), -10 (349;5), -11 (204;1), -15 (255;3) | Tổng tiêu hao theo CO, tiêu hao vật tư, chi tiết tiêu hao | ORD-11 `MaterialHistoryModal.tsx:20` `TODO(backend)`: chỉ hiện 1 dòng, thiếu query dedicate-history theo material |
| `contract` | MGT-RPT-02 (390;2), MGT-RPT-04 (384;2), STK-OUT-05 (268;1), STK-OUT-DTL (323;3), STK-REC-01 (494;3), -03 (452;3), -04 (600;3) | Inbound theo CO, outbound list/detail, nhập kho | STK-REC-01 (`page.tsx:103,482`) và STK-REC-03 (`:98,447`) `TODO(backend)`: chỉ trả header, thiếu chi tiết; picker PO/Material/Import chưa port → **trang nhập chưa hoàn chỉnh** |
| `delivery` | STK-OUT-01 (782;8), -02 (354;2), -03 (822;6), -04 (366;2) | Yêu cầu giao hàng (Delivery Request), Work Order, outbound | OUT-03 `:467` `TODO(backend)`: PrintExcel cần `fileData` base64; sync WMS bằng `fireAndLog` (không saga) |
| `monitoring` | ADJ-HIS-01, MGT-API-01, MGT-RPT-01/-03/-05/-06, STK-DED-01, STK-HIS-01/-02, STK-INV-01..07, STK-REC-02, WTZ-HIS-01 (19 trang, 189–447 dòng) | Lịch sử dedicate/điều chỉnh, API monitor, tồn kho, lịch sử nhập/xuất, đối soát | STK-INV-04 `useService.ts:33,163` `TODO(backend)`: import Excel đối soát chưa có GraphQL |
| `admin` | UI_ADM_001/002/003/008/023/026, MRP_SYS_03 (7 trang) | Quản trị user/role/menu... | Đi qua COM (BFF → usecase COM → gRPC COM); service MRP **không** implement ADM |
| `system` | warehouse (329 + modal 328) | Quản lý kho | `WarehouseMgmtService` (3 rpc) |
| **legacy/stale** | `stock/*` (8 trang), `report/MGT_RPT_03` | Pattern cũ, trùng chức năng trang mới; một số gọi REST không tồn tại (`/rest/api/inbound/exportExcel`) | Dead code [ĐX] |
| placeholder | `(dashboard)/page.tsx` (14 dòng) | Chỉ tiêu đề tĩnh | |

Chưa có trang Next.js cho 19 id route Webix legacy (`DASHBOARD`, `MRP-SYS-02`, `UI_ADM_006/015/022/024`, `MGT-COM-02`, `MGT-MAT-03/04`, `STK-ADJ-01/02`, `STK-MOV-01..05`, `STK-CYC-01..03`) [ĐX so khớp id; nhiều route có thể chỉ là định nghĩa thừa, GĐ].

### 1.2 Nhóm service MRP (`saas-mrp-service/src/domains`) [ĐX]
`adm`, `common`, `connectServices` (client sang WMS), `feature-public` (customer/category/product/material/sku/bom — dịch vụ **cho MES/LGS gọi**), `integration` (`MrpOrderProgressService` 3 rpc, `MrpBomDataService` 1, `MrpWmsLookupService` 5), `mgt` (customer order, PO creation/planning, purchasing, material, BOM, category, partner, CO calculation, plan shipment, consumption...), `public-apis` (stub), `report` (10 stub), `root-services`, `stk` (inbound/receiving, inventory, dedicate, delivery request/work order, outbound, reconciliation, audit), `ui-report`, `wms`.
Tổng: 89 controller, 312 `@GrpcMethod`, 95 repository, ~22.600 dòng.

### 1.3 Tính năng đã trace đủ 3 tầng (xem `ARCHITECTURE_ANALYSIS.md` mục 7)
Tìm kiếm CO (MGT-ORD-02); lưu CO + đồng bộ MES / đổi trạng thái + LGS (MGT-ORD-01); Purchasing/PO (MGT-PUR-01, `purchasingSaveDataPurchasing`); Delivery Request + WMS (STK-OUT-03); Admin đi qua COM.

### 1.4 Khoảng trống và code chết MRP [ĐX]
- Backend thiếu so với FE: `ExportExcelBOM`, `ExportTemplateImportCo`; `ApiMonitorService.GetBravoApiLogVO`, `FileRegistrationService.ManagerFile`, `MrpGatewayProtoService.Forward` không implement.
- `domains/report/services/*` (10 class): `loadTemplate('xxx.xlsx')` nhưng không có file `.xlsx` và không ai gọi. `public-apis/mes|logistic`: trả "requires HTTP client setup".
- Không có tương đương Bravo (kế toán) ở stack mới (legacy có).
- `invt-ded-dtl.repository.ts:21`: `TODO(legacy)`: SQL tính CO calculation còn inline, chưa migrate.
- FE: hook `useMrpApi` không được import; `next.config.mjs` `rewrites()` stale; upload ảnh gọi REST `rest/api/common/uploadSingleFile` trong khi BFF chỉ có GraphQL mutation `uploadSingleFile` (`saas-mrp-bff/.../common.resolver.ts:100`); route `/unauthorized` không tồn tại.

---

## 2. WMS

### 2.1 Route FE thực sự được đăng ký (`saas-wms-fe/src/routes/route.jsx`) [ĐX]

| Nhóm | Route | Chức năng | BFF → service |
|---|---|---|---|
| Quản lý | `/manager/MGT-COM-03` | Category | `mgt/category` |
| | `/manager/MGT-MAT` | Material management | `mgt/material-management` |
| | `/manager/MGT-LOCATION`, `/manager/STK-LOC-TP` | Location, loại location | `mgt/location-management` (8 rpc) |
| | `/manager/STK-INV-DATE`, `/manager/STK-INV-REC`, `/manager/STK-INV-HIS`, `/manager/STK-MOV-HIS` | Tồn kho theo ngày, đối soát, lịch sử tồn/di chuyển | `stk/inventory-by-date`, `inventory-reconcile` (4), `inventory-history` (10) |
| Văn phòng kho | `/office/STK-INV-LOC` | Tồn kho theo vị trí | `stk/current-stock-location` (BFF 13 / service 11) |
| | `/office/MGT-INSPECTION`, `/office/MGT-FABRIC` | Kiểm tra, quản lý vải | `mgt/inspection-management`, `mgt/fabric-management` |
| Inbound | `/office/inbound/STK-RCV-LST` (InboundEntry), `STK-RCV-HIS`, `STK-RCV-ZN` (PutAway) | Nhập kho theo PO, lịch sử, putaway/zone | `stk/inbound-entry` (11), `receiving-history`, `receiving-put-away` (2) |
| Outbound | `/STK-DLR-LST` (DeliveryDetail), `/office/outbound/STK-DLR-MNT` (DeliveryList), `STK-DLR-CFR` (+ outbound without DO), `STK-DLR-HIS` | Xuất kho, theo dõi giao, xác nhận (delivery note, shipping list), lịch sử | `stk/delivery` (9), `delivery-confirm` (6), `delivery-history` |
| Supplier | `/supplier/PUR-ORD`, `/supplier/MGT-BARCODE` | PO, barcode pallet/NVL, split qty | `supplier/*` (1+11), bwip-js |

Số operation FE theo nhóm (đếm trong `client.graphql`): WmsInventory 29, WmsDelivery 16, WmsStock 14, WmsBarcode 11, WmsInbound 9, WmsLocation 8, WmsFabric 8, nhóm adm/user/menu/authority ~19 (không còn route).

### 2.2 Nhóm module service WMS [ĐX]
`mobile` (PDA): `mobile-receiving` (6 rpc), `mobile-delivery` (8), `mobile-movement` (4). `integration` (gRPC server cho MRP): `delivery-request-sync`, `wms-receiving-plan`, `wms-query` (5 rpc), `mrp/save-in-out`. `schedules/daily-stock`: cron 01:00 Asia/Ho_Chi_Minh chụp tồn kho ngày trước cho mọi tenant. `report`: 29 service exceljs (port từ 36 template Excel legacy). `adm` còn 7 module (batch, button, code, company, item, system-config, warehouse).

### 2.3 Tính năng đã trace [ĐX]
Outbound web (`saveDelivery`, saga `WMS_WEB_OUTBOUND`); Receiving web + sync MRP (fire-and-log); Mobile outbound (`WMS_PDA_OUTBOUND` + MES), Mobile inbound (`WMS_PDA_INBOUND`, step MRP compensate là no-op `mobile-receiving.resolver.ts:169-172`). Chi tiết: `ARCHITECTURE_ANALYSIS.md` mục 7.1.

### 2.4 Khoảng trống WMS [ĐX]
- 26 op ADM ở BFF (`adm-btn-auth` 3, `authority-management` 6, `menu` 5, `popup-role-management` 4, `user-management` 8) **không có service** → UNIMPLEMENTED nếu gọi [GĐ runtime]. FE đã comment 11 route (8 ADM + InventoryAudit, ReturnManagement, InventoryRecDetail) nhưng `pages/system`, `pages/mgt/MGT-INV-*` và slice redux còn → dead code.
- Service untracked/chưa nối: `connectServices/mes/`, `connectServices/mrp/usecases/mrp-delivery-request/`; `syncGridToMrp` bị comment (`inbound-entry.service.ts:249`); `PublicApiCookie` không dùng.
- `InboundListController` của legacy không có bản tương đương mới.
- Hard-code tenant: `coCd == 'SAMBULONGAN'` (`StockLocationDetails.jsx:241-259`, `StockLocationForm.jsx:138`), danh sách SAMBU/SAMBULONGAN (`MaterialManagementControl.jsx:16-17`).
- Không có app PDA trong workspace; BFF cung cấp `wms-mobile.operations.graphql` (login, receiving 5, delivery 7, movement 4) và REST `/rest/api/auth/mobile/login`.

---

## 3. MES

### 3.1 Trang FE ↔ BFF ↔ domain [ĐX]

| Nghiệp vụ | FE page (`saas-mes-fe/src/app/(dashboard)/`) | BFF resolver (số op) | Domain / bảng chính | Ghi chú |
|---|---|---|---|---|
| Line | `line-list` | `line` (6) | `domains/line`, `mes_line` | |
| Line detail / nhân sự / location code | `line-detail` | `linedetail` (10) | `mes_empe`, `mes_line_map` | Import Excel `uploadLineDetail` |
| Line map | `line-map` | `linemap` (3) | `linemap`, `linemaphist`, `mes_line_map(_rpt)` | Cron lưu lịch sử hằng đêm nhiều khả năng **không chạy** [ĐX code; GĐ runtime] |
| Lịch nghỉ line | `holiday-config` | `linehol` (5) | `lineHoliday`, `mes_line_hol` | **FE đang chạy mock** (`USE_MOCK_DATA = true`, `.../holidayConfig/hooks/mock-data.ts:9`) dù BE đã có API |
| PIC | (trong line) | `pic` (3), `linepichis` (2) | `mes_pic`, `mes_line_pic_his` | `createPic` không có rule RBAC |
| Customer Order | `co`, `codetail` | `customerorder` (4), `customeorderdetail` (7), `customerorderdest` (1) | `mes_cust_ord_dtl`, `mes_cust_ord_dest` | Master CO nằm ở MRP |
| CO planning | `co-planning`, `co-planning-calendar`, `co-planning-data` | `customerorderplan` (11), `lineplan` (4) | `mes_cust_ord_pln`, `mes_line_pln` | Smart plan forward/backward (service 1.122 dòng) |
| SKU monitoring | `sku-monitoring`, `sku-monitoring/[...slug]` | `skumonitoring` (5) | `domains/skumonitoring` | Sync BOM từ MRP |
| BOM consumption | `bom-consumption` | `bomconsumption` (4), `bom` (5) | `mes_bom*` | |
| Box | `box-management` | `box` (3) | `mes_bx` | |
| Inbound/Outbound sản phẩm | `inbound`, `outbound`, `outbound-detail` | `inbound` (3), `outbound` (4), `outbounddetail` (2) | `mes_ib_prod`, `mes_ob_prod(_dtl)` | Gọi LGS khi xác nhận outbound **đang bị comment** (`domain.outbound.service.ts:395-407`); `obNo` sinh `MAX+1` không khoá |
| **WMS outbound (vật tư từ WMS)** | `material-list`, `material-detail` | `warehouseoutbound` (4), `warehouseoutbounddetail` (2) | `mes_wh_ob(_dtl)` | Nhận bằng saga gRPC; bản ghi tạo từ integration đã ở trạng thái `CONFIRMED` nên bước confirm trên UI gần như không còn ý nghĩa với dữ liệu từ WMS [ĐX code; GĐ ý định nghiệp vụ] |
| Inventory | `inventory`, `inventory-by-material` | `inventory` (1), `inventorybymaterial` (1) | | % WMS/MES lấy từ MRP `order-progress` |
| PDA history + dashboard | `submission-history`, `line-performance(-dashboard)`, `execution-monitoring-dashboard`, home | `pdahist` (9) | `mes_pda_his` | Redis → socket.io; payload hard-code `coCd:'SAMBU'` |
| Role | `role-management` | `role` (4) | `mes_role` | RBAC thật ở COM |
| Master data proxy | (không có page MES riêng) | `bom/category/customer/customerorder/material/product bulk*` (18) | gọi MRP `MRP_GRPC_ENDPOINT` | Không có handler ở domain MES |
| Auth/Company/Menu/Language/Upload | login (portal), sidebar, i18n | `com` (14), `auth` (2) | gọi COM | |

Placeholder/scaffold trong MES-FE: `login` (stub `<>Login page</>`), `example`, `test`, `test/color`, `test/fontSize`, `unauthorized`.

### 3.2 Module domain `saas-mes-domain` (~30 module, ~15,6k dòng) [ĐX]
line, linedetail, linemap(+hist), lineHoliday, lineplan, linepichis, pic, customerorder(+detail, +dest), customerOrderPlan, skumonitoring, bom, bomconsumption, box, inbound, outbound, outbounddetail, warehouseoutbound(+detail, +integration saga), pdahist, inventory, inventorybymaterial, role. `connectServices/{mrp,logistic}`: client sang MRP/LGS.
Service không có controller cho Category/Material/Product/Customer(master)/payment User dù load proto của chúng.

### 3.3 Tính năng đã trace đủ 3 tầng [ĐX]
Line list (`getLines`/`createLine`); WMS Outbound (nhánh `feature/SAAS-wms-outbound`); CO Planning – Smart plan (`getSmartPlan` → `calculateForwardPlanning:395`/`calculateBackwardPlanning:504`); PDA submission → Redis → socket.io dashboard.

### 3.4 Khoảng trống MES [ĐX]
Saga customer-order (`app/mes/integration/v1/customer_order.proto`) chưa có handler (0 `MesIntegrationCustomerOrder` trong `src`); `revertCreateWarehouseOutbound` có ở MES nhưng caller (WMS-BFF) chỉ log; Cron line-map; `AuditSubscriber` không đăng ký; test stale; `getLines` còn `SELECT current_schema()` + `console.log` debug mỗi lần gọi (`domain.line.service.ts:87-92`).

---

## 4. LGS (Logistics)

### 4.1 Module service `saas-lgs-service/src/domains` [ĐX]

| Nhóm | Module | Nội dung | Bảng |
|---|---|---|---|
| Import | `import/purchasing-order` (825 dòng) | PO nhập khẩu: create, list oversea/domestic, update inbound POs, refresh giá | `lgs_imp` |
| | `import/booking` (334) | CRUD booking nhập + detail | `lgs_imp_bkg`, `lgs_imp_bkg_dtl` |
| | `import/inbound` (98), `import/material` (31) | Inbound oversea list/export/detail; list material | |
| Export | `export/booking` (service 632, dto 1.162) | Booking xuất, detail, **khai báo hải quan**, recall, confirm SKU, shipment plan (+report), target detail, lịch sử confirm/recall (17+ rpc) | `lgs_exp_bkg`, `_dtl`, `_his`, `_cstms`, `_pln` |
| | `export/customerOrder` | Upsert CO từ MRP/MES, hoàn tất khai báo hải quan, lấy danh sách quốc gia từ MRP | `lgs_cust_ord` |
| | `export/bomConsume` (495), `export/bomUpdate` (385) | Định mức tiêu hao theo CO/SKU/material, cập nhật hàng loạt | `lgs_bom_csm` |
| | `export/materialInfo`, `export/payment` (+`paymentdetail`) | Thông tin vật tư; thanh toán (create/get/list/update/generate id/calculate paid qty) | `lgs_pay`, `lgs_pay_dtl` |
| Tích hợp ra | `connectSevices/mes` (outbound upsert), `connectSevices/mrp` (6 client: bomConsume, bomUpdate, country, sku, materialInfo, purchasing-order-detail) | Tên thư mục sai chính tả (thiếu `r`) | |
| Saga | `saga-integration/{customer-order,purchasing-order}` + `saga-log.repository.ts` | Handler forward/compensate idempotent qua `lgs_saga_log`; orchestrator ở `saas-mrp-bff/src/domains/lgs-integration` | `lgs_saga_log` |

Phần Export lớn hơn Import dù remote tên `saas-domain-importing-logistic`.

### 4.2 Trang FE `saas-lgs-fe/src/app/(home)` [ĐX]
Import: `po-list` (+ `domestics/[inbound-no]`), `inbound-list`, `inbound-detail`, `booking-list`, `booking-detail/[bkg-id]`, `booking-detail/add-booking`. Export: `export-booking-list`, `booking-detail/[rqstId]` (**2.092 dòng, một file**), `booking-detail/add-exp-booking`, `exp-by-co`, `bom-consume`, `bom-update`, `payment`, `shipment-calendar` (ngày/tuần/tháng), `shipment-plan-report`, `target-detail`.
Stub/chết: `app/login/page.tsx` (`handleLogin = async () => {}`), `export/po-list/page.tsx` (hàm rỗng), `import/[slug]/page.tsx` (`My Post: {slug}`), `export/payment/mock-api.ts` (không ai import), `constant/menu-mapping.ts` (`MENU_MAPPINGS = []`), thư mục `queries/inbount` (sai chính tả) song song `queries/inbound`.

### 4.3 Tính năng đã trace [ĐX]
Recall Export Booking (`exportBooking.service.ts:383-462`, gọi MES `upsertOutbound(EDITING)` ở `:450`; ở `updateExpBkg` lời gọi MES là fire-and-forget `.catch(console.error)` `:244-245`); Confirm SKU/BOM consume (`:488-585`); Saga MRP→LGS customer order.

### 4.4 Rủi ro riêng LGS [ĐX cấu trúc; hành vi runtime GĐ]
- R1: ba service export (`exportBooking.service.ts:128`, `exportBomConsume.service.ts:55`, `exportCustomerOrde.service.ts:45`) inject `EntityManager` mặc định (DB `DB_NAME`, không tenant) và gọi `.transaction()` — repository nhận `em` rồi dùng `em.getRepository(...)` (xem `repositories.module.ts:63-75`). Cần đối chiếu DB thật.
- FE gửi `coCd` từ `UserHelper.getCoCd()` trong body, service dùng để lọc SQL, không đối chiếu với tenant JWT.
- `yarn test` của service chạy 0 test (`testRegex .test.ts$` trong khi file duy nhất là `.spec.ts`); `saas-lgs-fe/src/graphql/client.ts:34` in token ra console.

---

## 5. COM (Common / Identity / Tenant)

### 5.1 Module backend `COM/factory-com-backend-service/src/module` (19 module) [ĐX]

| Module | Chức năng |
|---|---|
| `auths` | Login (JWT RS256), VerifyToken, GetCompanyCodeByUserId, GetUsers; `Logout` và `GetUserDetailById` **chưa implement** |
| `admin-users` (service 1.307 dòng) | CRUD user/admin user, đổi/reset mật khẩu, GetMe/UpdateMe |
| `companies`, `company-codes` | CRUD company; **provisioning tenant DB** (`genDBForNewCompany`), mã chung theo company |
| `menus`, `buttons`, `menu-buttons` | CRUD menu/button, gán button cho menu |
| `access-menu`, `access-roles`, `access-role-buttons` | Gán menu cho company (`updateMenuByCompany`), phân quyền role↔menu↔button, `CheckUserPermission` (CLT/CLV bypass; kiểm company-level `com_acc_mnu`, role-level `com_acc_role`, button-level `com_acc_role_btn`) |
| `roles` | CRUD, CopyRole, SaveAuthority |
| `language`, `language-management` | Bản dịch, quản lý key/language/import |
| `countries`, `system-config`, `upload-file`, `common-api`, `common-saga` | Quốc gia, cấu hình hệ thống, upload (lưu đĩa local), API monitor `com_api`, lưu trạng thái saga |

Seeder: `seed-seoyoung*`, `seed-hrm-*`, `seed-sambu-users`; migration chỉ 7 file cho SEOYOUNG/SAMBU. `tradepartner` có trong contract nhưng **không có module** ở backend.

### 5.2 COM BFF (63 op) và COM FE
BFF: auth (login, getCompanyCodeByUserId), admin-users (13), roles (7), menus (7), companies (5), language-management (10), lang (4), buttons (3), menu-buttons (3), access-roles (3), common-codes (3), access-role-button (1), users (1), file upload (1). Không có resolver cho `api-monitor`, `system-config`, `country`, `tradepartner` (có thể phục vụ BFF khác).
FE (Pages Router): `company-management`, `company-access-control`, `menu-management`, `button-management`, `role-authority`, `admin-menu-button-authority`, `admin-user-management`, `user-management`, `login` (luồng cũ), `403`. Stub/mock: `item-general` (mockData tĩnh), `api-button-mapping` (dữ liệu tĩnh), `button` (trang demo component), `api/hello.ts` (template). BFF có `language-management` (10 op) nhưng FE này không có trang tương ứng.

---

## 6. Portal

`saas-portal` (hiện hành) [ĐX]: login, launcher hệ thống (lọc giao của `getApplicationMenuByCompanyCode` ∩ `getApplicationMenuByUserId`; CLV/CLT luôn có COM; một hệ thống duy nhất thì tự chuyển hướng; không có thì trang "No Access"), profile (AccountInformation, SecuritySettings), logout, đa ngôn ngữ en/vi/ko, đồng bộ cookie SSO sang các FE con qua XHR `withCredentials`.
`portal-frontend`: bản cũ song song (cùng cây `src`, Next 13.5.4, middleware bị comment hoàn toàn); cả hai cùng đẩy image tên `saas/portal-frontend`, nên `saas-portal` là bản kế thừa [ĐX tên image; kết luận kế thừa GĐ có cơ sở].
Điểm cần lưu ý: hard-code demo (`item.loclNm === 'SNY'`, comment "remove soon", `login/page.tsx:111`); `deleteAllCORSAuthCookie()` không gọi MRP (logout không xoá cookie bên MRP, `set-cors-cookie.client.lib.ts:15-19`).

---

## 7. SEOYOUNG

### 7.1 Bản chất [ĐX]
Fork giữ nguyên lịch sử của `saas-bff`, `saas-mes-fe`, `saas-mes-domain`, `saas-protobuf` (root commit trùng hash, tôi đã đối chiếu), tách ~2026-02-23 → 03-08, commit riêng đầu tiên 2026-03-16 ("Update SEOYOUNG"). "SEOYOUNG" là mã module/product line (`DEFAULT_SITE_MODULE='SEOYOUNG'`). Tên khách hàng và ngành: repo không nêu [GĐ]. Hạ tầng riêng: pipeline `sy-uat`, protobuf riêng `@clv-saas-sy/saas-sy-protobuf`, phụ thuộc COM (`factory-com-protobuf` 0.8.64).

### 7.2 Phần phát triển riêng thật sự [ĐX]

| Tầng | Module | Chi tiết |
|---|---|---|
| Service (`domains/fcom`) | `business-partner` | 7 RPC: list, by keyword, by id, update, set use flag, create customer, create partner (repository 1.211 dòng; bảng `mdm_bp`, `mdm_bp_mgr`, ...) |
| | `specification` | List/save/delete (soft-delete), bảng `mdm_spec`, `mdm_spec_opt`, khóa UUID, `useFlag` Y/N |
| | `user-warehouse` | Warehouse + cây location (list, detail, subtree, check location code, save), bảng `mdm_whs`, `mdm_whs_loc` |
| | `common` | `generateUuid` (`gen_random_uuid()`) |
| BFF | `SpecificationResolver`, `UserWarehouseResolver`, `BusinessPartnerResolver` (4 Query + 4 Mutation), `CommonCodeResolver`, `LangResolver`, `UuidResolver` | Đặt tên ba tầng lệch nhau (class `Wms*Service`, proto `app.fcom.*`, resolver trong `presentations/mes`) |
| API Hub (`saas-sy-api`) | 45 REST controller + Swagger (COM auth/menu/common-code/code-mgmt, ~35 controller MES kế thừa, LGS import/export) | **Không có endpoint cho spec/warehouse/business partner** |
| FE (`saas-sy-fe`) | `master-data/business-partner` (~7.060 dòng), `warehouse` (+ location tree, 3.698), `specification` (2.571), `item` (2.064), `location` (1.822), `unit` (1.098), `template-crud` (mẫu CRUD), `dashboard` (4 màn dữ liệu tĩnh) | **77/95 page là placeholder** ("Sales --> Order Page"); component rất lớn trộn UI + GraphQL inline (2.827 / 2.481 / 1.666 / 1.326 dòng) |

Service SEOYOUNG giữ nguyên ~30 domain MES và `publicAPIs/bravo` (tích hợp Bravo, biến `BRAVO_PUBLIC_*`) kế thừa; đổi toàn bộ tên thư mục sang kebab-case tường minh (`customer-order`, `pda-history`, `bom-consumption`...).

### 7.3 Rủi ro và bất nhất SEOYOUNG [ĐX trừ ghi chú]
- Resolver mới (spec/warehouse/BP) không có entry trong `MESPermissionMap` mà guard fail-open → chỉ có xác thực, không RBAC (`saas-sy-bff/src/utils/permission/mes-permission.guard.ts`).
- `saas-sy-service` gọi gRPC sang LGS không gắn Authorization/service-token (đã bỏ `with-service-token.factory.ts`); host mặc định LGS 50051 khác 50057 [GĐ runtime: bị từ chối].
- 32 test của `saas-sy-service` import đường dẫn thư mục cũ nên gãy; không có test cho code mới. `getSpecificationList` nuốt `QueryFailedError` và trả danh sách rỗng (`specification.repository.ts:~110-113`).
- Lệch phiên bản protobuf: checkout local 0.1.12; service dùng 0.1.23, bff 0.1.21, api 0.1.6; thiếu `app/fcom/common` mà code đang dùng; 12 file `.tgz` bị commit.
- Doc `my_doc/SEOYOUNG/wiki-specification-*.md` đúng về luồng nhưng số dòng đã lệch sau commit 2026-04-20..22 (ví dụ `validate` nay là `async` ở `SpecificationFormPage.tsx:929`).
- `saas-sy-bff` và `saas-sy-service` đang checkout `feature/SY-spec-config-information`, chưa chắc đã merge vào `develop`.

---

## 8. Thư viện dùng chung

| Repo | Nội dung |
|---|---|
| `saas-protobuf` | 254 file `.proto` (tôi đếm lại): phân bố theo domain `mrp` 109, `mes` 59, `wms` 50, `logistics` 29, `payment` 4, `base` 3 (số liệu agent; tổng khớp 254); agent đếm 197 service, 754 rpc. `base/saga/v1/saga_context.proto` (envelope saga); các `*/integration/v1/*.proto` (MRP/WMS/MES/LGS); `src/redis/` (`RedisService`). 946 file code sinh được commit vào git |
| `COM/factory-com-protobuf` | ~18 `.proto` (origin): accessrole, accessrolebutton, adm/system_configuration, adminuser, auth, buttonmanagement, commonapi, company, companycode, country, lang, menu, menubutton, pagination, permission, role, tradepartner, userrole. Backend còn import `languagemanagement`, `upload_file`, `common_saga` mà local không có |
| `saas-common-ui` | ~38 thư mục component (Button, Input, Table, Datepicker, Sidebar/Navbar, Modal, TreeView, Dropdown, Toastify, Tabs...), ~17,2k dòng; trùng lặp song song (`CLVButton`/`ButtonCLV`, `CLVModal`/`ModalCLV`, ba bản Table...). 0 test/story |

---

## 9. Ma trận tích hợp giữa các phân hệ (hiện trạng stack mới)

| Từ → Đến | Kênh | Ai điều phối | Cơ chế lỗi |
|---|---|---|---|
| WMS → MRP (validate/update outbound) | gRPC `DeliveryRequestService.ValidateDataOutAcc/UpdateAccOutBound` | `saas-wms-bff` (saga) | Compensate `revertOutbound` (xoá cứng) + `revertAccOutBound` |
| WMS → MES (vật tư xuất) | gRPC `MesIntegrationWarehouseOutboundService.CallMesCreateWarehouseOutbound` | `saas-wms-bff`, `saas-mrp-bff` (usecase tồn tại nhưng không resolver MRP dùng) | Fire-and-log, nuốt lỗi |
| WMS inbound → MRP | gRPC `MrpInboundSyncUseCase.saveInbound` | BFF (`pushToMrpFireAndLog`) | Fire-and-log; mobile step MRP compensate no-op |
| MRP → WMS (receiving plan, delivery request sync) | gRPC (`wms-integration`) | `saas-mrp-bff` | Fire-and-log (`delivery-request.resolver.ts:186-265`) |
| MRP → LGS (CO/PO) | gRPC saga (`LGS_PUSH_CO`, `LGS_PUSH_PO`, `LGS_UPDATE_PO`) | `saas-mrp-bff` | Handler idempotent ở LGS |
| MRP → MES (CO) | gRPC `createCustomerOrderDetail/deleteCustomerOrderDetail` | `saas-mrp-bff` | Fire-and-log |
| MES → MRP (master data, tiến độ) | gRPC read-through (`feature_public`, `order-progress`) | `saas-mes-domain`, `saas-bff` | — |
| MES → LGS | gRPC (booking-activity, export-booking, export-customer-order) | `saas-mes-domain` | Lời gọi khi xác nhận outbound đang bị comment |
| LGS → MRP / MES | gRPC (6 client MRP; `UpsertOutbound` MES) | `saas-lgs-service` | `RpcException` ở recall; fire-and-forget ở `updateExpBkg` |
| WMS ↔ MRP (dữ liệu) | SQL trực tiếp bảng `mrp_*` trong cùng schema tenant | `saas-wms-service` | Coupling dữ liệu song song với gRPC |
| Mọi BFF → COM | gRPC (user, menu, company, code, upload, saga state, permission) | BFF | — |

---

## 10. Tóm tắt trạng thái hoàn thiện (để đối chiếu nhanh)

| Phân hệ | Phần "thật" | Phần dở dang / chết |
|---|---|---|
| MRP | 70 trang có op thật ở đủ 3 tầng; ~99% SQL port từ MyBatis | 2 rpc export thiếu; 5 trang `TODO(backend)`; trang `stock/*` legacy; stub `report/*`, `public-apis/*` |
| WMS | Inbound/outbound/inventory/location/mobile/barcode/fabric có code đủ tầng | 26 op ADM không có service; 11 route comment; code untracked chưa nối; saga recovery stub |
| MES | 32 trang, ~30 module domain, 4 luồng trace | Holiday FE mock; saga customer-order thiếu handler; cron line-map; test stale |
| LGS | Import + Export + saga handler | 3 trang stub; R1 (`EntityManager` không tenant); test gần như 0 |
| COM | Login, tenant provisioning, menu/role/button authority, language | `Logout` chưa implement; `tradepartner` không có module; 3 trang FE mock/demo |
| Portal | Login + launcher + SSO cookie | Lưu mật khẩu plaintext (remember me); test sót cấu hình |
| SEOYOUNG | Business Partner, Warehouse + Location, Specification, Item, Unit, Location | 77/95 page placeholder; test gãy; RBAC fail-open cho resolver mới |
