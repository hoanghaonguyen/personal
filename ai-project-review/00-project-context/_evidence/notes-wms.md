# Audit WMS — notes-wms.md

Ngày audit: 2026-11-28 (theo hệ thống). Chỉ đọc, không sửa source. Gốc workspace: `d:\HoangHao\CLV\SAAS_Internal\`.
Chú thích: **[ĐX]** = Đã xác minh (có file:dòng / lệnh git). **[GĐ]** = Giả định/suy luận, cần xác nhận.
Đường dẫn rút gọn: `SVC` = `saas-wms-service/src`, `BFF` = `saas-wms-bff/src`, `FE` = `saas-wms-fe/src`, `LEG` = `WMS/wms`.

---

## 0. Tóm tắt kiến trúc & phát hiện chính

**Kiến trúc stack mới [ĐX]:** `saas-wms-fe` (React) --GraphQL/HTTP--> `saas-wms-bff` (NestJS + Apollo, cổng 9095) --gRPC--> `saas-wms-service` (NestJS gRPC microservice, cổng 50055) --TypeORM/raw SQL--> PostgreSQL (DB-per-tenant `saas_<coCd>`, schema `<coCd>`). BFF còn gọi gRPC sang MRP (50054), MES (50056), COM/factory-com (50051).

**Quan hệ với legacy [ĐX]:** `saas-wms-service` KHÔNG phải repo mới hoàn toàn — nó là **fork của repo legacy** `clv-dev/factory/wms/wms` (remote khác: `clv-factory/saas/saas-wms.git`). Hai repo chung lịch sử đến commit `786337a5` (2025-06-13, chính là HEAD của `WMS/wms`). Sau đó 15 commit (CI/CD, SSO) rồi commit **`b0e5f53f` "New WMS" ngày 2026-04-22 (Dai Ho): 928 files, +14.151/-60.988 dòng** — xoá Java/Spring + client CRA khỏi repo, thay bằng NestJS. Tức migration Java→NestJS là một "big-bang rewrite" trong 1 commit, sau đó 61 commit trong 2026-05 để hoàn thiện/sửa.

**Thay đổi quan trọng so với `chat-trace-outbound-api.md` [ĐX]:** tài liệu trace mô tả đúng **legacy Java** (đã đối chiếu `LEG/server/src/main/java/com/clv/wms/stk/services/impl/DeliveryServiceImpl.java:308` validateDataOutAcc, `:428` updateActOutbound, `:140` @Transactional) nhưng **KHÔNG còn đúng với stack mới**:
1. Không còn REST + cookie (`PublicApiCookie`) — nay là gRPC với `x-service-token` + JWT. (`SVC/utils/public-api-cookie.ts` chỉ còn trả URL và không được dùng.)
2. Orchestration chuyển từ `saveDelivery` (trong service WMS) sang **saga ở BFF** (`BFF/presentations/wms/resolvers/stk/delivery/delivery.resolver.ts:116-298`).
3. **Thứ tự đảo ngược**: legacy = validate MRP → ghi WMS → updateActOutbound (cùng 1 DB tx, rollback thủ công). Mới = **ghi WMS TRƯỚC (commit) → MRP validate → MRP update**, lỗi thì bù trừ bằng `revertOutbound` (xoá cứng). Xem §3.6.
4. **MES được gọi trực tiếp từ BFF** (gRPC `MesIntegrationWarehouseOutboundService.CallMesCreateWarehouseOutbound`), fire-and-log, **không có lọc tenant SAMBU ở BFF** (legacy-MRP lọc `"SAMBU"` ở phía MRP). Cần agent MRP/MES xác nhận MRP `UpdateAccOutBound` mới có còn tự gọi MES không (nguy cơ gọi đôi).

**Rủi ro nổi bật (chi tiết §9):**
- Compensation `revertOutbound` xoá cứng (`DELETE`) và saga recovery chỉ là stub (`markFailed`).
- Không có khoá bi quan (`FOR UPDATE`) ở bất kỳ đâu trong service; sinh khoá chứng từ `MAX+1` không khoá → race.
- RBAC server-side cho thao tác WMS **không được thực thi ở BFF** (`MESPermissionMap` không có key `wms*`).
- Service-token fallback giữa service↔service thực tế không dùng được (interceptor đòi `usrCoCd` từ JWT).
- BFF WMS kéo theo toàn bộ bề mặt MES (121 ops) + Logistics (68 ops) + 26 ops adm không có service backing.
- Code chưa commit trong `saas-wms-service` (untracked): `connectServices/mes/` và `connectServices/mrp/usecases/mrp-delivery-request/`.
- Test gần như bằng 0; CI không có stage lint/test; `env/.env.dev|.local` và `.npmrc` (có dòng `_authToken`) được commit.

---

## 1. Thống kê git

| Repo | Remote | Nhánh hiện tại | #commit (HEAD) | Commit đầu | Commit cuối | Ghi chú |
|---|---|---|---|---|---|---|
| `saas-wms-fe` | `clv-factory/saas/saas-wms-fe` | `feature/SAAS-fix-bugs-receiving-list` | 54 | 2026-03-30 (Dai Ho, "Initial commit") | 2026-05-28 (Hao Nguyen) | Top: Dai Ho 30, Nam Nguyen 8, Thanh Nguyen Danh 5, Hao Nguyen 4 |
| `saas-wms-bff` | `clv-factory/saas/saas-wms-bff` | `feature/SAAS-sync-data-WMS-to-MES` | 934 | 2024-01-29 (NguyenAnhNha "Init project") | 2026-05-26 (Bao Phan) | Lịch sử thừa kế từ BFF gốc (hieu.nguyen 144, Nguyen Huu Hoang 64…); 119 commit từ 2026-01-01 |
| `saas-wms-service` | `clv-factory/saas/saas-wms` | `feature/SAAS-sync-data-WMS-to-MES` | 3479 | 2022-07-20 (huy.pham) | 2026-05-26 (Thanh Nguyen Danh) | 3416 commit kế thừa legacy + 63 commit sau "New WMS" |
| `WMS/wms` (legacy) | `clv-dev/factory/wms/wms` | `develop` | 3401 | 2022-07-20 | 2025-06-13 (merge) | Theo năm: 2022=70, 2023=2380, 2024=937, 2025=14. **Ngừng phát triển từ giữa 2025** |

Nhánh nổi bật: FE: `develop, uat, main, develop-old, update-saas, feature/SAAS-delivery-work-order, feature/SAAS-fix-search-barcode, feat/SAAS/fix-export-barcode-mgt`. BFF: `develop, uat, production, main, feature/SAAS-delivery-history, feature/SAAS-update-inventory, feat/SAAS/fix-receiving-zone, get-delivery-code-from-com-cd`. Service: thêm `prod-sambu, production-demo, master, feature/saas-update-location-management-and-type, fix-bug-location-when-outbound, fix/SAAS-SSO-WMS-logout-navigation-link-predev-portal, feature/SAAS-fix-bugs-delivery-monitoring`. Legacy: 33 nhánh (prod-sambu, prod-sambu-2025-07-22, saas-uat, 236_public_API_WMS_to_MRP, mobile-login-api, modify-api-mobile, ...).

**Trạng thái working tree [ĐX]:**
- `saas-wms-service`: `git status` → untracked `src/domains/connectServices/mes/` và `src/domains/connectServices/mrp/usecases/mrp-delivery-request/` (chưa commit; hiện **không được module nào import** — xem §3.3).
- `WMS/wms` (legacy): 2 file sửa chưa commit — `DeliveryMapper.xml` (thêm subquery `mtrl_seq` từ `wms_invt_dtl`) và `defineDeliveryDetailTable.js` (thêm cột "Material Sequence"). Tức vẫn có người đụng legacy gần đây để tham chiếu nghiệp vụ mtrlSeq mới.
- `saas-wms-fe`, `saas-wms-bff`: sạch.

---

## 2. Nghiệp vụ WMS (chung)

[ĐX] Quản lý kho vật tư (material: vải, phụ liệu — có "fabric management", "color", "spec") cho nhà máy may (khách SAMBU/SAMBULONGAN xuất hiện trong code: `LEG/.../publicAPIs/services/PublicApiCookie.java` case `SAMBULONGAN`/`SAMBU`; `FE/pages/stock/inventory/STK-INV-LOC/StockLocationForm.jsx:138`). Người dùng: nhân viên kho/văn phòng kho (web) và operator dùng PDA/handheld (mobile — API `wmsMobile*`, file `saas-wms-bff/wms-mobile.operations.graphql`, header ghi "PDA / mobile app"). App mobile **không nằm trong workspace** [ĐX: không có thư mục nào].

Domain thực sự có code [ĐX, đối chiếu service controllers]:
- **Inbound/Receiving**: nhập theo PO (`stk/inbound-entry`: SaveInboundEntry, AddInboundEntry, AddInboundEntryWithoutPo, PutAway, SaveReceivingZone, các export), `stk/receiving-history`, `stk/receiving-put-away`, `stk/stock-receiving`, `supplier/purchase-order` (GetListPONo), `supplier/barcode-management` (barcode pallet/NVL, split qty), `mgt/purchase-order-popup`.
- **Outbound/Delivery**: `stk/delivery` (list/detail/work-order/save/import-export Excel/outbound without DO), `stk/delivery-confirm` (xác nhận, delivery note, shipping list), `stk/delivery-history`.
- **Inventory/Stock**: `stk/current-stock-location`, `stk/inventory-history` (+ daily/now stock exports), `stk/inventory-by-date`, `stk/inventory-reconcile` + `stk/inventory-rec-detail` (yêu cầu đối soát/kiểm kê), `mgt/inventory-audit`, `mgt/inventory-return`.
- **Master/Quản lý**: `mgt/location-management` (+ location type), `mgt/material-management`, `mgt/fabric-management`, `mgt/inspection-management`, `mgt/category`, `mgt/material-popup`.
- **Mobile (PDA)**: `mobile/mobile-receiving` (6 RPC), `mobile/mobile-delivery` (8), `mobile/mobile-movement` (4: chuyển vị trí/pallet, reconcile list).
- **Adm (tối thiểu)**: batch/button/code/company/item/system-config/warehouse (7 module).
- **Integration (MRP→WMS, gRPC server)**: `integration/delivery-request-sync` (UpdateDeliveryRequest), `integration/wms-receiving-plan` (InsertReceivingListByPo), `integration/wms-query` (5 RPC: GetTotalStockByMaterials, GetInventoryHistory, GetDeliveryRequests, GetReceivingOrders, GetAuditInfo), `mrp/save-in-out` (SaveInbound).
- **Schedule**: `schedules/daily-stock` cron 01:00 Asia/Ho_Chi_Minh (snapshot tồn kho ngày trước cho mọi tenant).
- **Report/Export**: 29 service Excel (`SVC/domains/report/services/*`) — port từ 36 file `LEG/.../report/*` (exceljs + bwip-js tạo barcode).

---

## 3. Repo `saas-wms-service` (NestJS gRPC)

### 3.1 Stack [ĐX — `saas-wms-service/package.json`]
- NestJS `^10.2.10` (common/core), `@nestjs/microservices ^10.3.0` + `@grpc/grpc-js ^1.9.14` (Transport.GRPC), `@nestjs/typeorm ^10.0.1` + `typeorm ^0.3.18` + `pg ^8.11.3`, `@nestjs/jwt ^11.0.2` (RS256), `@nestjs/schedule ^4.1.1`, `@nestjs/swagger ^7.2.0` (khai báo; không thấy dùng trong main.ts), `exceljs ^4.4.0`, `bwip-js ^4.1.1`, `lru-cache ^7.18.3`, `class-validator ^0.14`.
- Proto: `@clv-factory-saas/saas-protobuf 0.1.78` (registry GitLab riêng). Repo local `saas-protobuf/package.json` ghi `0.1.77` — **hai số khác nhau**, chưa rõ bản nào publish.
- TS `^5.3.3`, ESLint `^10.1.0` flat config (`eslint.config.mjs`), Prettier `^3.8.1`, Husky 8, Jest 29/ts-jest.
- Không dùng GraphQL, không dùng message broker (chỉ gRPC) [ĐX: không có dependency kafka/rabbit/bull].

### 3.2 Cấu trúc & luồng
- Entry: `SVC/main.ts:10` `NestFactory.createMicroservice(AppModule, getGRPC())`; cổng `process.env.PORT || 50055` (`SVC/helpers/setup.ts`). `getGRPC()` liệt kê thủ công các package + file proto (≈42 package).
- Global: `GrpcJwtGuard` (main.ts:12), `ValidationPipe{transform,whitelist}` (13), `UserContextInterceptor` + `GrpcResponseInterceptor` (21).
- Mô hình mỗi use-case: `<name>.controller.ts` (`@GrpcMethod`) → `<name>.service.ts` → `<name>.repository.ts` (SQL). 10 domain module (`domains/{adm,common,mgt,stk,supplier,mrp,mobile,schedules,report,integration}`) + `connectServices/{mrp,mes}`.
- 253 file `.ts` trong `src`; ~15.5 nghìn dòng trong `domains` (kể cả report); lớn nhất: `stk/inbound-entry/inbound-entry.repository.ts` 857 dòng, `mobile/mobile-delivery/mobile-delivery.repository.ts` 757, `mobile-receiving.repository.ts` 663.
- **168 `@GrpcMethod`** (đếm grep) ↔ BFF WMS 188 ops (xem §4.4).

### 3.3 Giao tiếp ra ngoài từ service [ĐX]
| Use case | File | Dùng ở đâu |
|---|---|---|
| `MrpLookupUseCase` (gRPC MRP `app.mrp.integration.v1`) | `connectServices/mrp/usecases/mrp-lookup` | `inbound-entry.repository/service`, `delivery-confirm.repository` |
| `MrpAuditPublicUseCase` (`app.mrp.stk.audit_public`) | `mrp-audit-public` | `mgt/inventory-audit/inventory-audit.service.ts:6,34` |
| `MrpInboundSyncUseCase` (`app.mrp.inbound.service.v1`) | `mrp-inbound-sync` | `inbound-entry.service.ts:34,60` nhưng lời gọi **bị comment**: `inbound-entry.service.ts:249` `// const mrpMsg = await this.syncGridToMrp(...)` → `syncGridToMrp` (L256) là **dead code**; sync nay do BFF làm |
| `MrpDeliveryRequestUseCase` (validateDataOutAcc/updateAccOutBound) | `mrp-delivery-request/` (**untracked**) | **Không có nơi nào inject** (grep) → dead code; saga ở BFF làm việc này |
| `MesWarehouseOutboundUseCase` + `isMesOutboundEnabledForCoCd` (env `MES_OUTBOUND_ENABLED_COCDS`, `connectServices/mes/mes-tenant-policy.ts`) | `connectServices/mes/` (**untracked**) | **Không được import** (`MesConnectServicesModule` không thuộc module nào) → dead; allowlist tenant chưa được dùng |
- Mọi client gọi ra bọc `createServiceTokenGrpcClient` (`SVC/infrastructure/grpc/with-service-token.factory.ts`): gắn `authorization` (JWT hiện tại từ ALS) + `x-service-token` + timeout mặc định 10s (`GRPC_CALL_TIMEOUT_MS`).
- URL MRP: `MRP_GRPC_ENDPOINT || 0.0.0.0:50054`; MES: `MES_GRPC_ENDPOINT || 0.0.0.0:50056`. `mrpServiceUrl` (REST 8777) + `PublicApiCookie` chỉ có định nghĩa, **không được dùng** [ĐX: grep].

### 3.4 Auth/AuthZ & multi-tenant [ĐX]
- `GrpcJwtGuard` (`SVC/infrastructure/guards/grpc-jwt.guard.ts`): verify JWT RS256 (public key env `JWT_PUBLIC_KEY`, `app.module.ts`); chấp nhận thay thế bằng `x-service-token` (`timingSafeEqual`, L9-12, 46, 59, 67). Decorator `@Public()` tồn tại nhưng **không có handler nào dùng** (grep trong service = 0).
- `UserContextInterceptor` (`SVC/infrastructure/interceptors/user-context.interceptor.ts`):
  1. Lấy `usrId, usrCoCd, whCd` từ payload JWT đã verify (`metadata.user`) và `x-wh-cd` (do BFF set);
  2. `usrCoCd` thiếu → `BadRequestException('Invalid tenant id')` (L63); regex `^[a-z0-9_]+$` (L156);
  3. Lấy `DataSource` theo tenant từ `TenantDataSourceManager` (LRU 30, ttl 10 phút, `max:3` connection/tenant; DB `saas_${tenantCoCd}`, schema `tenantCoCd` — `tenant-datasource.manager.ts:10,49,56`);
  4. Mở `QueryRunner`, `SET search_path TO ${tenantCoCd}, public` (L74), `startTransaction` (L75), chạy handler trong `AsyncLocalStorage` (`utils/user-context.ts`: `getManager()`, `getCurrentCoCd()`, `getCurrentWhCd()`...), `commit` (L94) / `rollback`.
  → **Mỗi RPC = 1 transaction bao toàn handler**; repo gọi `manager.transaction()` lồng bên trong (TypeORM → SAVEPOINT). Handler "bắt lỗi và trả `status:'fail'`" (vd `MobileDeliveryRepository.saveOutbound`) → outer vẫn COMMIT phần ngoài savepoint.
- **Lỗ hổng chức năng [ĐX, đọc code — chưa chạy thử]**: nhánh `isServiceCall` (service-token không kèm JWT hợp lệ) qua được Guard nhưng interceptor vẫn đòi `metadata.user.usrCoCd` (chỉ set khi JWT verify OK) → request chỉ có service token sẽ nhận `Invalid tenant id`. Comment trong `with-service-token.factory.ts` nói "fallback cho cron/recovery" nhưng không chạy được. Cron `daily-stock` không dùng đường này (tự mở DataSource). [GĐ] MRP gọi các RPC integration của WMS phải mang JWT user.
- AuthZ (phân quyền nút/menu): **không có trong service**; module `adm_btn_auth/authority/user/menu/popup-role` đã bỏ khỏi service (TODO ghi "adm_com_cd not in tenant DB": `adm/code-mgmt/code-mgmt.repository.ts:9`, `adm/company/company-management.repository.ts:13`, `adm/shared/common-code.repository.ts:4`, `stk/inbound-entry/inbound-entry.repository.ts:95`, `stk/receiving-put-away/receiving-put-away.repository.ts:17`).

### 3.5 Database [ĐX]
- PostgreSQL; **DB-per-tenant** `saas_<coCd>` + schema `<coCd>`; `synchronize:false`; naming `SnakeNamingStrategy` (`infrastructure/postgresql/datasource/naming.strategy.ts`).
- **Không có migration trong repo**: script `migration:*` trong package.json trỏ `src/infrastructure/postgresql/migrations` — thư mục này **không tồn tại** (chỉ có `datasource/`); `AppDataSource` (`datasource/app-datasource.ts`) trỏ `__dirname + '/../entities/*'` và `'/../migrations/*'` (cũng không tồn tại; entities thật ở `src/entities`) → CLI migration không chạy được như khai báo. DDL schema tenant nằm ngoài repo [GĐ: do COM/MRP hoặc DBA]. `my_doc/ddl_xoilac_mrp.txt` là của MRP.
- 25 entity (`src/entities`): `wms_aud, wms_cmdt, wms_cust, wms_de_ord, wms_ib_his, wms_invt, wms_invt_dtl, wms_invt_dtl_his, wms_invt_dtl_rpt, wms_invt_his, wms_invt_rpt, wms_invt_rqst, wms_invt_rqst_dtl, wms_loc, wms_loc_tp, wms_mtrl_dtl, wms_mtrl_ib, wms_mtrl_ob, wms_mtrl_rtn, wms_ob_his, wms_rcv_ord, wms_stk, wms_stk_his, wms_token, wms_zn`. Entity **không khai báo quan hệ** (`@ManyToOne/@OneToMany/@JoinColumn` = 0), **không có `@Index`/`@Unique`** (grep) → constraint/index nằm ở DB ngoài repo [GĐ].
- **Truy cập dữ liệu chủ yếu raw SQL**: `.query(` = 231 chỗ; `createQueryBuilder` = 57; `getRepository/find/save/insert/update` ≈ 100 (regex rộng, chỉ mang tính tương đối). SQL viết tay đọc cả bảng **MRP** (`mrp_mtrl, mrp_de_wo, mrp_cust, mrp_cust_mtrl, mrp_wh, mrp_cate...`) **trong cùng schema tenant** (vd `stk/delivery/delivery.repository.ts:118-124, 363-433`) → WMS và MRP **chia sẻ chung DB/schema tenant**; coupling dữ liệu trực tiếp song song với gRPC. Không có entity cho `mrp_*`.
- Tham số hoá `$1..` đúng chuẩn; `SET search_path` nội suy chuỗi nhưng có regex whitelist; `generateKeyWms` nội suy từ hằng số nội bộ (OK).

### 3.6 Trace 1 — Outbound "saveDelivery" (web) [ĐX]
FE `pages/stock/outbound/STK-DLR-LST/DeliveryDetailForm.jsx:244` `outboundApi.saveDelivery(values)` → `FE/api/Inventory/Outbound/outboundApi.js:61-65` (mutation `WmsDeliverySaveDocument`, payload `{items, deOrdNo}`; **không gửi whCd** — kho lấy từ cookie `current_whs_id` → URL `?whsId=` ở `FE/graphql/client.js`) → BFF `DeliveryResolver.saveDelivery` (`BFF/presentations/wms/resolvers/stk/delivery/delivery.resolver.ts:116`):
1. L128 `validateDeliveryItems` (trùng mtrlSeq; pick > locQty) → nếu lỗi trả Excel lỗi base64.
2. L155 `service.saveDelivery` → gRPC `DeliveryService.SaveDelivery` → `SVC/domains/stk/delivery/delivery.controller.ts` → `delivery.service.ts` → `delivery.repository.ts:78-136 persistPickUpItems`: sinh `obNo` (`generateKeyWms('OUT')`) → trong `manager.transaction`: `deductLocationInventory` (UPDATE `wms_invt.qty_no`, L138-153 — *bỏ qua im lặng nếu remain<0, và chỉ cập nhật dòng đầu tiên hợp lệ rồi return*), `addMaterialPickUpTotal` (`wms_de_ord.ttl_qty_no`), `bulkInsertOutboundLines` (INSERT `wms_mtrl_ob`), `splitInventoryDetailAfterPickUp` (tách `wms_invt_dtl`, key `MDFK`), `updateStatusByDeliveryOrder` (`wms_de_ord.sts_cd` → COMPLETED/INPROGRESS), `insertDeliveryHistory` (`wms_ob_his`). Trả `{obNo, savedLines}`.
3. BFF L169-244 `SagaRunner.run` flow `WMS_WEB_OUTBOUND`, 3 step: `WMS_WEB_OUTBOUND_SAVE` (compensate = `mobileService.revertOutbound`), `MRP_VALIDATE_OUTBOUND` (`validateDataOutAcc` gRPC MRP; lỗi → throw `{type:'VALIDATION'}`), `MRP_UPDATE_OUTBOUND` (`updateAccOutBound`; compensate `revertAccOutBound`).
4. L261-295: nếu saga COMPLETED → gọi MES `callMesCreateWarehouseOutbound` qua `apiLog.fireAndLog` (lỗi bị **nuốt**, chỉ log vào `com_api`) — `BFF/common/api-log/api-log.client.ts:54-68`.
- State saga lưu ở **COM** (`com_saga`, `com_saga_step` qua gRPC `CommonSagaService`, `BFF/common/saga/common-saga.grpc.setup.ts`, `saga.runner.ts`).
- Khác legacy: legacy validate MRP **trước khi ghi** (`DeliveryServiceImpl.java:308`), 1 transaction DB; mới: **WMS commit trước**, validate MRP sau → lỗi validate phải `revertOutbound` (xoá cứng `wms_invt_his`, `wms_ob_his`, `wms_mtrl_ob`, hoàn tồn — `SVC/domains/mobile/mobile-delivery/mobile-delivery.repository.ts:236-296`). `revertOutbound` **không xoá dòng `wms_invt_dtl` mới tách** (`INSERT_PICKED_INVT_DTL_SQL`, `delivery.repository.ts:325`) [GĐ: có thể mồ côi dòng detail `use_flg='N'`].

### 3.7 Trace 2 — Receiving (web) + sync MRP [ĐX]
FE `STK-RCV-LST/InboundEntry` → BFF `InboundEntryResolver.saveInboundEntry/addInboundEntry/addInboundEntryWithoutPo` (`BFF/.../stk/inbound-entry/inbound-entry.resolver.ts:88-143`) → gRPC `InboundEntryService.*` → `SVC/domains/stk/inbound-entry/inbound-entry.service.ts: processInboundEntry` (L221): với mỗi grid: `generateKeyWms('IN')` → `validateGrid` (âm, vượt PO qty, vị trí tồn tại/cho phép inbound (`wh_knt_flg`,`fac_knt_flg`), vật tư/vị trí/zone đang trong reconcile, fabric split) → `persistGrid` (tx: upsert `wms_rcv_ord`, upsert `wms_invt` + history, insert `wms_mtrl_ib`, `wms_invt_dtl`, `wms_ib_his`, key `MDFK`/`PLT`). Sau đó BFF `pushToMrpFireAndLog` (resolver L241+) gọi `MrpInboundSyncUseCase.saveInbound` — **fire-and-log, lỗi bị nuốt** → WMS và MRP có thể lệch mà chỉ có dòng log `com_api`. Khác mobile (saga có compensate).

### 3.8 Trace 3 — Mobile (PDA) saveOutbound + sync MES [ĐX]
PDA → BFF `BFF/presentations/wms/resolvers/mobile/mobile-delivery/mobile-delivery.resolver.ts:129` `wmsMobileDelivery_saveOutbound`; saga `WMS_PDA_OUTBOUND` (steps L162/201/229, run L269, MES fire-and-log L309) → service `MobileDeliveryService.saveOutbound` (`mobile-delivery.service.ts:76-115`: validate list, location cho phép outbound, vật tư/vị trí đang reconcile…) → `MobileDeliveryRepository.saveOutbound` (L164) → `persistOutbound` + `processOutboundItem` (L324+: so khớp `ut_qty` → lỗi `Data has been changed`, cap theo `ord_qty - ttl_qty`, trừ `wms_invt` (lỗi nếu âm), insert `wms_mtrl_ob`, `wms_invt_his`…). `revertOutbound` là compensation. Mobile receiving tương tự: saga `WMS_PDA_INBOUND` 2 step, **step MRP compensate = no-op** (`mobile-receiving.resolver.ts:169-172`, tự ghi "No MRP-side revert RPC yet").
Commit liên quan: `d4f326c1 "sync data WMS to MES"` (2026-05-26, +170 dòng `mobile-delivery.repository.ts`), `88bbfffd "Fix sync data Delivery Monitoring -> WMS Outbound"`.

### 3.9 Test / CI / Deploy (service) [ĐX]
- **Không có test nào** (`*.spec.ts` = 0; script `test` trỏ `./test/jest-e2e.json` — thư mục `test/` không tồn tại → `yarn test` hỏng).
- `.gitlab-ci.yml` chỉ include `deployment/.gitlab-ci-dev.yml` + `-uat.yml` (production/test comment-out). Stages: `build → deploy → clean`; **không có stage lint/test**. Build chạy khi MR đích `develop`; deploy `docker run` trên runner `saas-be-dev` (`--memory=2g --cpus=1.0`), `envsubst < env/.env.template > .env.production`.
- `cleanup-dev` chạy `docker system prune -a --volumes -f` (xoá mọi image/volume không dùng trên runner dev — rủi ro nếu runner dùng chung).
- Dockerfile: `deployment/Dockerfile.dev` (node:20-bullseye build → final `yarn start` = `nest start` với NODE_ENV=production; `COPY --from=build /app .` gồm `.npmrc` sinh từ CI có token → **token nằm trong layer image dev**); `Dockerfile.prod` (xoá `.npmrc`, tini, HEALTHCHECK wget). Không có docker-compose cho service.
- Env (`env/.env.template`): `DB_HOST/PORT/NAME/USERNAME/PASSWORD/LOGGING, JWT_PUBLIC_KEY, JWT_EXPIRATION, INTERNAL_SERVICE_TOKEN, MRP_SERVICE_URL, FILE_STORAGE_PATH, SYSTEM_USER_ID, PORT`; code còn đọc `MRP_GRPC_ENDPOINT, MES_GRPC_ENDPOINT, MES_OUTBOUND_ENABLED_COCDS, WMS_TENANT_LIST, GRPC_CALL_TIMEOUT_MS` (**không có trong template**).
- **Đã commit vào git**: `env/.env.dev`, `env/.env.local` (DB host `10.0.0.74:54325`, tên DB, user — không thấy `DB_PASSWORD`), `.npmrc` (có dòng `_authToken` — **giá trị không được kiểm tra**; cần xác nhận placeholder hay token thật).

---

## 4. Repo `saas-wms-bff` (NestJS GraphQL)

### 4.1 Stack [ĐX — package.json]
NestJS `^10.2.10`, `@nestjs/graphql ^12.0.11` + `@nestjs/apollo ^12.0.11` + `@apollo/server ^4.9.5` + `graphql ^16.8.1` (code-first, `autoSchemaFile`, `sortSchema`), `@nestjs/microservices ^10.3.0` + `@grpc/grpc-js` ép `1.10.4`, `jsonwebtoken ^9.0.2` (RS256), `ioredis ^5.4.1`, `@nestjs/websockets/platform-socket.io ^10.3.10`, `@faker-js/faker`, `@nestjs/typeorm`/`pg` (khai báo nhưng **không dùng trong WMS**: `TypeOrmModule` chỉ ở `infrastructure/postgresql/repositories.module.ts` và module này **không được import** trong `app.module.ts`), `exceljs`, `bwip-js`, `cookie-parser`; proto: `@clv-factory-saas/saas-protobuf 0.1.78`, `@clv-factory-com/factory-com-protobuf 0.8.72`. Jest 29 (+swc), ESLint 8, TS 5.3. `package.json name = "@factory/saas-bff"` (kế thừa BFF gốc).

### 4.2 Cấu trúc [ĐX]
`src` 865 file. `main.ts`: prefix `rest`, `cookie-parser`, body limit 50MB, CORS từ `CORS_ALLOWED_ORIGINS` (rỗng → reflect mọi origin, `credentials:true`), `GraphQLContextInterceptor` global, cổng `PORT||9095`.
- `presentations/{wms,mes,logistics,auth,com}`: resolver GraphQL — đếm `@Query/@Mutation`: **wms 188, mes 121, logistics 68, com 14, auth 1**. WMS BFF **import cả MES + Logistics resolvers/services** (`app.module.ts`: `ResolversModule` MES, `LogisticResolversModule`, `LogisticsServicesModule`, `ServicesModule` MES) — bề mặt API thừa (copy từ `saas-bff`), đòi `LGS_GRPC_ENDPOINT`/`MES_GRPC_ENDPOINT`.
- `domains/wms/{services,usecases}`: tầng service/usecase mỏng; **96 file `*.grpc.setup.ts`** → mỗi usecase tự đăng ký 1 `ClientsModule` (nhiều channel gRPC tới cùng `WMS_GRPC_ENDPOINT`).
- `common/saga` (7 file): `SagaRunner` (start→step→compensate ngược, heartbeat 5s), `SagaStateClient` (gRPC `CommonSagaService` của COM), `SagaRecoveryService` (poll 30s, **chỉ gọi `markFailed` — chưa replay**, `saga.recovery.ts:61-66`, comment "Phase 5.6 will dispatch…").
- `common/api-log` (`ApiLogClient.wrap/fireAndLog` ghi `com_api` ở COM).
- `graphql.schema.gql` 8.003 dòng được commit (auto-generated) + `wms-mobile.operations.graphql` 323 dòng (operation cho app mobile: `mobileLogin`, receiving 5, delivery 7, movement 4).
- `GraphQLContextInterceptor` (`infrastructure/interceptors/graphql-context.interceptor.ts`): đọc `?whsId=<uuid>` trên URL GraphQL → gọi MRP `MdmWarehouse.getById` để ra `whsCd`, đặt vào `AsyncLocalStorage` (`infrastructure/context/request-context.ts`) → `auto-metadata-grpc-client.factory.ts` gắn header gRPC `authorization`, `x-service-token`, `x-wh-cd` cho mọi lời gọi.

### 4.3 Auth/AuthZ [ĐX]
- `GraphQLAuthGuard` + `HttpAuthGuard` global (`app.module.ts:63-70`): verify JWT RS256 bằng `JWT_PUBLIC_KEY` (`auth/jwt-auth.service.ts`), yêu cầu `usrId`; HTTP chấp nhận thêm cookie `token`. `@Public()` chỉ ở `mobileLogin` (GraphQL) và `POST /rest/api/auth/mobile/login` (`presentations/auth/*`); login gọi COM `auth.v1`.
- `MESPermissionGuard` global: map `fieldName` → button/menu (`utils/permission/mes-permission-map.ts`); **bản đồ chỉ gồm op MES — 0 key `wms*`** và guard `if (!rule) return true` (`mes-permission.guard.ts:30`) → **mọi thao tác WMS không bị kiểm tra RBAC phía BFF**; FE chỉ ẩn/hiện nút bằng context menu/button (`FE/graphql/button-context.link.js`, `menu-context.link.js`) [GĐ: chỉ chặn ở UI].
- Tenant = `usrCoCd` trong JWT → JWT được chuyển tiếp xuống service. BFF không tự lọc tenant.
- GraphQL: `introspection` tắt ở production; CORS cấu hình 2 chỗ (`main.ts` và `graphql.module.ts` có `origin:true`); có csrfPrevention header.

### 4.4 So khớp BFF ↔ Service
BFF WMS ops theo module khớp 1:1 số RPC cho phần lớn module (đếm grep). **Không có backing trong service** (service không đăng ký package, `SVC/helpers/setup.ts`): `adm/adm-btn-auth` (3), `adm/authority-management` (6), `adm/menu` (5), `adm/popup-role-management` (4), `adm/user-management` (8) = **26 ops**. Protos vẫn có trong `saas-protobuf/src/app/wms/adm/{adm_btn_auth,authority_management,menu,popup_role_management,user_management}`; FE `client.graphql` vẫn chứa 19 operation `wmsUserManagement/wmsMenu/wmsAuthority/wmsPopup…` nhưng **route FE tương ứng đã comment** → gọi sẽ UNIMPLEMENTED [GĐ — chưa chạy thử]. Chênh số nhỏ khác: `mobile-delivery` BFF 7 vs service 8, `mobile-receiving` 5 vs 6, `current-stock-location` 13 vs 11; `common/barcodes` (BFF) ↔ `common/barcode` (service) khác tên thư mục [GĐ: chưa so từng RPC].

### 4.5 Test/CI/Deploy
- Test: `src/domains/__tests__/auth.service.spec.ts` (1 file); script `test` trỏ `test/jest.config.js` — **không tồn tại**.
- CI giống service (dev/uat; không lint/test); `Dockerfile` ở root bake `SAAS_PROTO_PAT_TOKEN`, `COM_PROTO_PAT_TOKEN`, `JWT_SECRET`, `JWT_ALGO` bằng `ARG/ENV` (legacy từ BFF gốc; code mới dùng RS256 public key); `deployment/Dockerfile.prod` sạch hơn (tini, HEALTHCHECK, xoá `.npmrc`).
- `env/.env.dev|.env.local|.env.template` commit; `.env.dev` chỉ có endpoint localhost; `.env.template`: `COM/LGS/MES/MRP/WMS_GRPC_ENDPOINT, INTERNAL_SERVICE_TOKEN, JWT_PUBLIC_KEY, PORT, CORS_ALLOWED_ORIGINS`. `.npmrc` commit (2 registry GitLab, có `_authToken` — chưa kiểm giá trị).

---

## 5. Repo `saas-wms-fe` (React)

### 5.1 Stack [ĐX — package.json]
React `^18.1.0` + CRA `react-scripts 5.0.1` qua `@craco/craco ^7.1.0` (alias `redux` → `src/redux`, `craco.config.js`), `react-router-dom ^6.30`, `@reduxjs/toolkit ^2` + `react-redux ^9` (10 slice, chủ yếu cho trang adm/popup), `@apollo/client ^4.1.6` (`fetchPolicy: no-cache`), `graphql 16.14.0`, `antd ^6.3.7` + thư viện nội bộ `@clt-saas-ui/saas-common-ui 0.1.38` (adapter `AntdButtonAdapter/ModalAdapter/TableAdapter` + script `scripts/migrate-antd-*.js`; đang **chuyển dần antd → CLV UI**), `tailwindcss 3` + `flowbite(-react)`, `styled-components`, `sass`, `i18next ^21` + `react-i18next ^11` + http backend (`public/locales/{en,ko,vi}`), `axios ^1`, `jwt-decode`, `js-cookie`, `antd-table-saveas-excel`, `react-excel-renderer`. ESLint 9 + sonarjs, Prettier 3, Husky + lint-staged. Không có file test.
- Codegen: **script tự viết** `scripts/gen-client-js.js` biến `src/graphql/client.graphql` (1.880 dòng; 148 operation) → `client.generated.js` (2.205 dòng); `@graphql-codegen/*` có trong devDependencies nhưng script nói rõ không dùng.

### 5.2 Cấu trúc [ĐX]
`src` 379 file. `index.js` (Router → Redux Provider → ApolloWrapper → App); `routes/AuthRoute.jsx` (không có cookie `token` → redirect `${REACT_APP_PORTAL_URL}/login`, SSO qua portal) + `WarehouseProvider` (`context/WarehouseContext.jsx`: chọn kho, lưu cookie `current_whs_id`); `graphql/client.js` (Apollo link chain `errorLink → menuContextLink → buttonContextLink → authLink → httpLink`, thêm `?whsId=` vào URL, `Authorization: Bearer <token từ cookie JS>`); `api/*` (wrapper gọi Apollo), `pages/*`, `components/*`.
- JWT lưu **cookie đọc được bởi JS** (`utils/TokenService.js` dùng `js-cookie`) → rủi ro XSS.
- `REACT_APP_BACKEND_SERVER_URL` (`:8091`) vẫn dùng ở `core/axiosClient.js:7` và `utils/upload.js:37` (đường REST legacy cho upload/axios) [ĐX].

### 5.3 Trang thực sự được route (`routes/route.jsx`) [ĐX]
Dashboard `/`; `/manager/MGT-COM-03` Category; `/manager/MGT-MAT` MaterialManagement; `/manager/MGT-LOCATION` Location; `/manager/STK-LOC-TP` LocationType; `/manager/STK-INV-DATE`, `/manager/STK-INV-REC`, `/manager/STK-INV-HIS`, `/manager/STK-MOV-HIS`; `/office/STK-INV-LOC` StockLocation; `/office/MGT-INSPECTION`; `/office/MGT-FABRIC`; Inbound: `/office/inbound/STK-RCV-LST` (InboundEntry), `STK-RCV-HIS`, `STK-RCV-ZN` (PutAway, +`/STK-RCV-ZN` trùng); Outbound: `/STK-DLR-LST` (DeliveryDetail), `/office/outbound/STK-DLR-MNT` (DeliveryList), `STK-DLR-CFR` (DeliveryConfirm, + `outboundWithoutDo`), `STK-DLR-HIS`; Supplier: `/supplier/PUR-ORD`, `/supplier/MGT-BARCODE`. 11 route đã comment (adm: Company, ItemGeneral, SystemConfiguration, ButtonMgmt, MenuMgt, UserMgt, UiAndButtonAuthority, CodeMgmt; và InventoryAudit, ReturnManagement, InventoryRecDetail) nhưng thư mục `pages/system`, `pages/mgt/MGT-INV-*` và redux slice tương ứng vẫn còn → **dead code**. `StockLocationDetails.jsx:241-259`, `StockLocationForm.jsx:138` hard-code `coCd == 'SAMBULONGAN'`; `MaterialManagementControl.jsx:16-17` hard-code list SAMBU/SAMBULONGAN.
- Phân bổ operation FE (đếm tên query/mutation trong `client.graphql`): WmsInventory 29, WmsDelivery 16, WmsStock 14, WmsBarcode 11, WmsInbound 9, WmsLocation 8, WmsFabric 8, nhóm adm/user/menu/authority ~19 (không còn route).
- Mobile: **không có FE mobile trong workspace**; BFF cung cấp op cho PDA.

### 5.4 CI/Deploy
- `.gitlab-ci.yml` include dev + uat. `deployment/Dockerfile.dev` node:20-alpine → `yarn build` rồi `CMD yarn start` (= `cross-env PORT=3005 craco start`, **chạy dev-server** thay vì phục vụ `build/`; PORT cứng 3005 trong script). Root `Dockerfile` (node:16-alpine + nginx 1.21) + `nginx.conf` (SPA fallback, cache static) + `docker-compose.prod.yml` (cổng 8081) là đường **khác, có vẻ không dùng trong CI** (node16 [GĐ] có thể không tương thích @apollo/client 4/antd 6).
- Env FE: `REACT_APP_PORTAL_URL, REACT_APP_BACKEND_SERVER_URL, REACT_APP_BFF_URL (:9095/graphql), REACT_APP_UPLOAD_URL, REACT_APP_SITE_MODULE`. `.env.dev/.env.local` commit (chỉ URL localhost `wms.localhost.saas`).

---

## 6. `WMS/wms` — Legacy Java [ĐX]

- Repo gồm `server/` (Gradle) + `client/` (CRA).
- **Server**: Spring Boot `2.5.5`, Java `1.8` (`server/build.gradle`), MyBatis (`mybatis-spring-boot-starter 2.0.1`, **90 mapper XML**, 0 chỗ dùng `${}` → không nội suy SQL), PostgreSQL driver `42.2.19`, Spring Security + JWT (`java-jwt 3.3.0`, `jjwt 0.6.0`, `JwtFilter`), `springdoc-openapi-ui 1.5.9`, POI `4.1.0`, barbecue/okapibarcode, Lombok, Hikari max 3. Test: 1 file `WmsApplicationTests.java`.
- **Cấu trúc package `com.clv.wms`**: `adm` (13 controller: user, role, menu, button auth, authority, batch, code, company, item, system config, warehouse, popup role, auth…), `common` (6), `mgt` (9), `stk` (13 controller, gồm `InboundListController` — không thấy bản tương ứng ở stack mới), `supplier`, `mobile` (3 controller `/api/mobile/{delivery,movement,receiving}`), `mrp` (`SaveInOutMrpController` → `/publicApi/saveInbound`), `publicAPIs/PublicApiCookie`, `report` (36 template Excel), `schedules/DailyStockInsertSchedule`, `security`. Tổng 49 controller, ~252 mapping annotation, 529 file Java.
- **Multi-tenant legacy**: 1 DB, cột `co_cd` + `AuthUserHelper.getCoCd()` (55 file dùng), bảng `adm_*` (user/role/menu/btn) cùng DB (`adm_com_cd` 33 lần, `adm_usr` 24...). Mới: DB-per-tenant, `adm_*` chuyển sang COM.
- **Giao tiếp MRP legacy**: REST `PublicApiCookie.publicApiMRPRequest` — login form `/login` lấy cookie phiên theo tenant (`SAMBULONGAN`→SBLA, `SAMBU`→SBVN, default); config `connect.mrp.public-url`, `connect.mrp.{SBVN,SBLA,default}.{user,pass}` (`application.properties`, đọc env; giá trị `jwtSecret`/`default-password` **không kiểm tra** có placeholder hay literal). Gọi `/api/deliveryreq/validateDataOutAcc` (L308) và `/api/deliveryreq/updateActOutbound` (L428) trong `saveDelivery` `@Transactional` (L140); lỗi MRP → `setRollbackOnly` — **đúng với phần WMS của `chat-trace-outbound-api.md`** (phần MRP→MES thuộc code MRP, ngoài phạm vi, không xác minh ở đây).
- **Bảng DB chính (đếm trong mapper)**: `wms_invt, wms_invt_dtl, wms_mtrl_dtl, wms_loc, wms_rcv_ord, wms_invt_rqst, wms_invt_his, wms_loc_tp, wms_mtrl_ob/ib, wms_de_ord, wms_ib_his, wms_ob_his, wms_aud, wms_cmdt, wms_mtrl_rtn, wms_token` + đọc `mrp_mtrl, mrp_cust_mtrl, mrp_cust, mrp_cate, mrp_de_wo, mrp_wh, mrp_ib_dtl, mrp_pur_ord_dtl` — **trùng với 25 entity của service mới** → mô hình dữ liệu giữ nguyên.
- **CI legacy**: `.gitlab-ci.yml` + `deployment/.gitlab-ci-{develop,pre-develop,production,uat}.yml` (dotfile, tracked); `server/Dockerfile` (jre-8 từ registry nội bộ `10.0.0.89:5555`); client Docker + nginx.
- **Client legacy**: React 18 + CRA 5, `antd ^4.21`, RTK 1.8, axios (REST); có trang `Login` (FE mới bỏ Login, SSO qua portal).
- **Mức tương ứng stack mới**: controller `stk/mgt/supplier/mobile/mrp/common` → 1:1 module gRPC; `adm` 13 → 7 (còn batch/button/code/company/item/sys-config/warehouse; user/role/menu/auth/btn → COM); `report` 36 → 29 service exceljs; thiếu: `InboundListController`. Logic được **port có chú thích** (vd `inbound-entry.service.ts` "mirrors legacy InboundEntryServiceImpl.java lines 432-461"; `delivery-request-sync.service.ts` "Mirror legacy WmsDeliveryRequestService.updateStatusWms"). Mobile REST legacy `/api/mobile/*` + `/publicApi/saveInbound` ↔ GraphQL `wmsMobile*`.

---

## 7. So khớp module FE ↔ BFF ↔ Service

| Chức năng (route FE) | FE api | BFF resolver (ops) | Service module (RPC) | Ghi chú |
|---|---|---|---|---|
| Receiving list/entry `STK-RCV-LST` | `api/Inventory/Inbound` | `stk/inbound-entry` (11) | `stk/inbound-entry` (11) | Sync MRP ở BFF fire-and-log |
| Receiving history | — | `stk/receiving-history` (1) | (1) | |
| Put-away / zone `STK-RCV-ZN` | — | `stk/receiving-put-away` (2) | (2) | |
| Delivery monitoring `STK-DLR-MNT` / detail `STK-DLR-LST` | `outboundApi.js` | `stk/delivery` (9) | `stk/delivery` (9) | Saga WMS→MRP→MES ở BFF |
| Delivery confirm `STK-DLR-CFR` | — | `stk/delivery-confirm` (6) | (6) | note/shipping list Excel |
| Delivery history `STK-DLR-HIS` | — | `stk/delivery-history` (1) | (1) | |
| Stock by location `STK-INV-LOC` | `stockLocationApi.js` | `stk/current-stock-location` (13) | (11) | chênh 2 |
| Inventory history / movement `STK-INV-HIS`,`STK-MOV-HIS` | `inventoryHisApi.js` | `stk/inventory-history` (10) | (10) | export daily/now stock |
| Inventory by date | `inventoryByDateApi.js` | `stk/inventory-by-date` (2) | (2) | |
| Reconcile `STK-INV-REC` | `inventoryReconcileApi.js` | `stk/inventory-reconcile` (4) | (4) | `inventory-rec-detail` có BFF+service nhưng route FE comment |
| Location / type `MGT-LOCATION`,`STK-LOC-TP` | `locationApi.js` | `mgt/location-management` (8) | (8) | |
| Material mgmt, Fabric, Inspection, Category | `materialMgt.js`, `fabricApi.js`, `inspectionApi.js`, `categoryApi.js` | `mgt/*` | `mgt/*` | |
| Purchase order / Barcode mgmt | `purchaseOrderApi.js`, `barcodeManagementApi.js` | `supplier/*` (1+11) | (1+11) | bwip-js |
| Inventory audit / return | `inventoryAudit.js`, `inventoryReturn.js` | `mgt/inventory-audit`(5), `inventory-return`(3) | idem | **route FE comment** |
| Adm: user/menu/authority/btn/popup-role | `userMgtApi.js`, `menuMgtApi.js`, `uiAndButtonAuthorityApi.js`, `roleManagementPopupApi.js` | 26 ops | **không có** | dead end-to-end |
| Mobile receiving/delivery/movement | (app PDA ngoài workspace) | `mobile/*` (5/7/4) | `mobile/*` (6/8/4) | `wms-mobile.operations.graphql` |
| Integration MRP→WMS | — | — | `integration/*` (3 service) + `mrp/save-in-out` | gRPC server cho MRP |

---

## 8. Điểm thiếu thông tin / cần xác nhận
1. Giá trị thật của `_authToken` trong `.npmrc` (3 repo) và `jwtSecret`/`default-password` ở legacy `application.properties` (cố ý không mở nội dung để tránh lộ secret). Cần người có quyền xác nhận placeholder/literal.
2. DDL/migration tenant DB nằm ở đâu (index, FK, unique trên `wms_*`; ai tạo `saas_<coCd>`)?
3. MRP `UpdateAccOutBound` (gRPC mới) còn tự gọi MES không (legacy chỉ SAMBU)? Nếu có → gọi đôi với BFF. `RevertAccOutBound` bên MRP đã triển khai chưa (BFF compensate gọi nó).
4. MES `MesIntegrationWarehouseOutboundService` có tự lọc tenant không? BFF không lọc; allowlist `MES_OUTBOUND_ENABLED_COCDS` trong service (untracked) chưa dùng.
5. App PDA mobile nằm repo nào?
6. `saas-protobuf` local `0.1.77` vs service/BFF dùng `0.1.78`.
7. Nhánh `production`/`prod-sambu`/`production-demo` của service: trạng thái triển khai thật (CI chỉ dev/uat).
8. Chênh số RPC BFF↔service (mobile-delivery, mobile-receiving, current-stock-location, barcodes) — chưa so từng RPC.
9. Chưa chạy ứng dụng/test; mọi nhận định về hành vi runtime (UNIMPLEMENTED, service-token fallback, orphan `wms_invt_dtl`) là suy ra từ đọc code.

---

## 9. Chất lượng & rủi ro (xếp ưu tiên)

| # | Mức | Rủi ro | Bằng chứng |
|---|---|---|---|
| 1 | Cao | Saga: WMS commit trước rồi mới validate MRP; compensate `revertOutbound` xoá cứng, không idempotent; recovery cron là stub | `delivery.resolver.ts:169-244`; `mobile-delivery.repository.ts:236-296`; `saga.recovery.ts:61-66` |
| 2 | Cao | Không có khoá hàng/optimistic lock (grep `FOR UPDATE\|pessimistic\|setLock` = 0); `deductLocationInventory` bỏ qua im lặng khi thiếu hàng và `return` sau dòng đầu | `delivery.repository.ts:138-153` |
| 3 | Cao | Sinh khoá chứng từ `MAX(RIGHT(key,4))+1` không khoá, suffix 4 chữ số (tối đa 9999/ngày/loại) → race/trùng khoá | `SVC/domains/common/manage-generate-key/manage-generate-key.service.ts:22-37` |
| 4 | Cao | RBAC WMS không thực thi ở BFF (map chỉ cho MES; `!rule → true`) | `mes-permission.guard.ts:30`, `mes-permission-map.ts` (0 key wms) |
| 5 | Cao | Sync inbound web → MRP và outbound → MES đều fire-and-log, lỗi nuốt → lệch dữ liệu không cảnh báo | `inbound-entry.resolver.ts:241+`, `api-log.client.ts:54-68`, `delivery.resolver.ts:266-294` |
| 6 | Trung bình | Service-token fallback không dùng được (interceptor đòi usrCoCd JWT) | `grpc-jwt.guard.ts:59,67` vs `user-context.interceptor.ts:63` |
| 7 | Trung bình | WMS BFF phơi MES(121)+Logistics(68)+26 adm ops không backing → bề mặt tấn công & nợ kỹ thuật | `BFF/app.module.ts`, đếm @Query/@Mutation |
| 8 | Trung bình | Secrets/config trong git & image: `.npmrc` (có authToken), `env/.env.dev\|local` (IP DB nội bộ), Dockerfile.dev giữ `.npmrc` trong image; BFF root Dockerfile bake PAT/JWT_SECRET qua ENV | `git ls-files`, `deployment/Dockerfile.dev` |
| 9 | Trung bình | Test ≈ 0 (BFF 1 file; service/FE 0); script test trỏ file không tồn tại; CI không lint/test; `docker system prune -a --volumes` trên runner dev | §3.9, §4.5 |
| 10 | Trung bình | Code chưa commit: MES/MRP delivery-request use-case (service); dead code `syncGridToMrp`, `PublicApiCookie`, `selectDefaultCodeList` trả `[]` (stub `delivery.repository.ts:30-35`), BFF `infrastructure/postgresql/*` không dùng; FE 11 route + pages/redux adm chết | các mục trên |
| 11 | Trung bình | Hard-code tenant ở FE (`SAMBULONGAN`, `SAMBU`) | `StockLocationForm.jsx:138`, `MaterialManagementControl.jsx:16-17` |
| 12 | Thấp | `DB_LOGGING` mặc định vẫn log `query` (`logging: ['query','error','warn']`) + interceptor log `warn` mỗi request → log SQL/nhiễu ở production | `tenant-datasource.manager.ts`, `user-context.interceptor.ts:77` |
| 13 | Thấp | JWT trong cookie JS-readable; CORS BFF reflect-any-origin khi env rỗng + `credentials:true` | `TokenService.js`, `main.ts:16-24` |
| 14 | Thấp | Cron `daily-stock` chạy ở mọi instance (không leader lock) [GĐ nếu >1 replica]; liệt kê tenant bằng `pg_database LIKE 'saas_%'` qua kết nối DB `postgres` (cần quyền rộng) | `daily-stock.service.ts:19-70` |
| 15 | Thấp | Dependency thừa ở BFF (ioredis, socket.io, faker, typeorm/pg), tên package `@factory/saas-bff` | package.json |

Duplication: pattern recipe/resolver/usecase/grpc.setup lặp ~96×; 4 subquery `styleNm/qltyDesc/colrDescDo/facNm` lặp trong 3 hằng SQL (`delivery.repository.ts:363-488`); `parseIssDate/parseIbDate/mergeActInfo` lặp giữa web/mobile resolver.
