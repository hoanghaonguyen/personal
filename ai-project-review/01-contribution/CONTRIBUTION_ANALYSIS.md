# CONTRIBUTION_ANALYSIS – Đánh giá đóng góp của Hao Nguyen trong nền tảng SaaS Factory

> Ngày phân tích: 2026-12-19. Giai đoạn 2, dựa trên bối cảnh ở `../00-project-context/`.
> Quy ước: **[ĐX]** = đã kiểm chứng bằng git/source; **[GĐ]** = giả định/suy luận, cần xác nhận.
> Chưa có nội dung CV (chưa được yêu cầu). Không sửa source. Không ghi secret.

---

## 1. Phạm vi & phương pháp (độ tin cậy của số liệu)

**Danh tính git được tính là của bạn** [ĐX – bạn xác nhận]: `Hao Nguyen`, `Hoang Hao Nguyen` (email `hao.nh@cyberlogitec.com`).
`Hao NH <hao.nh@clv.local>` (16/119 commit duy nhất theo hash) – **bạn đã xác nhận là của bạn** (2026-12-19). Ví dụ: `saas-mrp-service d03091c7` "get material with CO selected".
Việc dùng AI trong quá trình làm được phân tích riêng tại [AI_USAGE_ANALYSIS.md](AI_USAGE_ANALYSIS.md).
Đã loại trừ: `Nguyen Huu Hoang`, `Hoang Nguyen`, `hao.nt`/`Nguyen Thi Hao`, `HoangNhan`… (khác người).

**Cách làm sạch số liệu** (số thô gây hiểu sai nên đã xử lý):

| Bước | Kết quả |
|---|---|
| `git log --all --no-merges --author=hao.nh@` trên 34 thư mục repo (gồm cả clone `draft/`, `MRP-old/`, `WMS-old/`) | 183 dòng thô |
| Gộp theo hash duy nhất | 119 |
| Loại stash (`index on …`, 0 file) | còn commit thật |
| Gộp bản sao do rebase/cherry-pick/clone (cùng repo-family + subject + số file + ±dòng) | **71 commit logic** |
| Loại file sinh tự động khi đếm dòng: `package-lock.json`, `yarn.lock`, `src/gRPC/generate/*`, `docs/PROTO.md`, `graphql.schema.gql`, `*.generated.*` | **+7.373 / −3.921 dòng "có ý nghĩa"** |

Lưu ý phương pháp [ĐX]:
- Số dòng thô rất nhiễu: ví dụ `saas-wms-service 01943c28` +11.589 dòng thực chất là `package-lock.json` (code thật ≈ 460 dòng); `saas-wms-bff 78dfb3ac` +17.150 là lock file (code thật ≈ 190).
- `saas-mrp-service` 2 commit `df67e4b1` và `6d2b4eb7` (+276/−276 mỗi cái, XML mapper MyBatis, khác subject) thực chất là cùng một thay đổi – chưa được gộp, đang **đếm đôi** trong 7.373.
- "Dòng còn sống" tính bằng `git blame -w -M -C` trên **HEAD đang checkout** của từng repo (đa số là nhánh `feature/SAAS-sync-data-WMS-to-MES`, không phải `develop`) và chỉ trong các file bạn từng sửa.
- **Git chỉ là cận dưới** của đóng góp: không thấy công việc review, phân tích nghiệp vụ, hỗ trợ test/UAT, họp, làm việc trong các repo bị loại (`Accounting`, `clt-com`, `infoplus_accounting`), hay code chưa commit/push. Không có Jira/MR/review comment trong dữ liệu.

## 2. Tổng quan định lượng [ĐX]

- Khoảng thời gian có commit: **2025-11-25 → 2026-05-28**.
- Phân bố 71 commit logic theo tháng: 2025-11: 4 · 2025-12: 1 · 2026-01/02: **0** · 2026-03: 30 · 2026-04: 9 · 2026-05: 27.
  - Khoảng trống 12/2025 → 03/2026 (gần 3 tháng, chỉ 1 commit SSO) – **không có commit trong các repo thuộc phạm vi**. [GĐ] có thể bạn làm ở repo bị loại trừ (Accounting…) hoặc việc khác; cần bạn xác nhận để báo cáo không hiểu sai.
- Phân bố theo repo (commit logic | dòng thêm/xóa có ý nghĩa | số lượt file):

| Repo | Commit | +/− |
|---|---|---|
| `saas-mrp-fe` | 21 | +1.720/−1.430 |
| `saas-mrp-service` | 13 | +1.083/−916 (gồm Java/MyBatis thời trước rewrite) |
| `saas-wms-service` | 8 | +1.789/−795 |
| `SEOYOUNG/saas-sy-fe` | 6 | +1.490/−382 |
| `saas-wms-fe` | 7 | +307/−138 |
| `saas-mrp-bff` | 5 | +196/−31 |
| `saas-wms-bff` | 3 | +315/−9 |
| `COM` (backend/bff/frontend) | 3 | +423/−206 |
| `saas-protobuf` | 2 | +14/−1 |
| `portal-frontend`, `saas-mes-fe`, `sy-service` | 1 mỗi repo | nhỏ |

- **Dòng còn sống tại HEAD (blame) ≈ 2.040 dòng** trong 14 repo. Lớn nhất: `saas-sy-fe` 791 (WarehouseFormPage 342, SpecificationFormPage 269), `saas-wms-service` 428 (`delivery.repository.ts` 253, `delivery-work-order-template.ts` 147), `saas-wms-bff` 311 (`delivery-error-excel.ts` 99, `delivery.resolver.ts` 69), `saas-mrp-fe` 172, `saas-wms-fe` 142 (`DeliveryDetailForm.jsx` 90).
  - Tỉ lệ sống thấp ở MRP (service 21/630 dòng trong file đã chạm) vì **công việc 03/2026 làm trên stack Java/MyBatis + Webix, sau đó bị thay bằng bản NestJS/Next.js rewrite ngày 2026-04-22** (người rewrite chủ yếu là `Dai Ho`, không phải bạn) [ĐX]. Đó không phải lỗi chất lượng; nhưng nghĩa là phần lớn code MRP 03/2026 không còn trong sản phẩm hiện tại.
- Merge commit do bạn tạo: mrp-fe 1, mrp-service 1, wms-service 1, wms-bff 1, wms-fe 1.

## 3. Các mảng đóng góp (theo chủ đề, đã đọc diff)

### 3.1 COM / Portal – lọc theo công ty ở User Management (11/2025) [ĐX]
Commit `f5b0c360` (backend, +86/−41), `421ebd69` (BFF), `63c611b3` (FE, +305/−160), `4ec2487e` (portal login). Chạy xuyên 4 repo (backend-service → bff → frontend → portal) với cùng một chủ đề "filter by company". Đã vào mainline. Còn sống: `admin-user.service.ts` 18 dòng, `UserManagement/*` ~84 dòng.
**Nhận xét:** đúng mẫu vertical-slice qua các tầng; quy mô nhỏ–vừa. [GĐ] đây là bài làm quen kiến trúc BFF/GraphQL/gRPC.

### 3.2 SSO đăng nhập WMS qua Portal (2025-12-06) [ĐX]
`saas-wms-service c032b61e` (17 file, +173/−35): thay đổi cả `client/` (`TokenService.js`, `AuthRoute.jsx`, `axiosClient.js`, `common.js`) lẫn `server/` Java (`JwtFilter.java`, `JwtProvider.java`, `application*.properties`).
**Nhận xét:** đây là phần **bảo mật/xác thực nhạy cảm** (xác minh JWT RS256 do COM cấp trong WMS legacy Java). Là công việc có giá trị tích hợp cao dù ít dòng. **Hạn chế:** WMS Java legacy này sau đó bị thay bằng NestJS (2026-04-22) nên đoạn Java không còn là hiện trạng; phần cần kiểm chứng thêm là phần client React (nay vẫn dùng ở `saas-wms-fe`) [GĐ]. Không có test đi kèm.

### 3.3 MRP – Material Consumption / tồn kho waiting-zone / đồng bộ tồn kho (03/2026) [ĐX]
Chuỗi commit cùng ngày–cùng chủ đề trên 3 tầng: FE (Webix, `MGT_ORD_10/13/15`, `STK_INV_01/05/07`, `MGT_RPT_01`), BFF (`material-consumption`, `amount-percentage`, `addition-quantity`), service Java (mapper + XML `SubStockInvMapper.xml`, `MaterialConsumptionMapper.xml`, `SyncInventoryMapper.xml`).
- Điểm lớn nhất: `saas-mrp-fe 8a4dbdcf` (+826/−779, 12 file, "inventory for waiting zone"), `63518e4a` (+383/−357, "synchronized inventory UI").
- Có phần lớn "fix/…": sửa cột hiển thị, đổi tên field cho khớp response BE (`83b49d65`), fix bug đồng bộ.
**Nhận xét:** thể hiện năng lực nắm nghiệp vụ kho/tiêu hao NVL và làm end-to-end trong 1–2 ngày/feature (cùng ngày xuất hiện FE+BFF+service). **Điểm yếu:** (a) cùng một thay đổi xuất hiện 2 lần (`df67e4b1`/`6d2b4eb7`) và lặp lại ở clone `draft/`/`MRP-old/` – dấu hiệu quy trình nhánh/rebase chưa gọn; (b) commit 8a4dbdcf ~1.600 dòng đổi, lẫn format/đổi tên với logic, khó review; (c) toàn bộ Java/Webix này đã bị thay thế → giá trị tồn tại chủ yếu ở **tri thức nghiệp vụ** [GĐ].

### 3.4 MRP (stack mới Next.js/NestJS) – chọn vật tư theo CO, BOM, picker (04–05/2026) [ĐX]
- "get material with CO selected" xuyên 4 repo trong cùng ngày 2026-05-07: `saas-protobuf b1cbb189` (thêm `coNoList` vào `material_inquiry.proto`) → `saas-mrp-service d03091c7` → `saas-mrp-bff 85af3b45` (6 file, đủ lớp usecase/service/controller/resolver) → `saas-mrp-fe 67c79465`.
- Fix BOM (`8a003034`, `1df68138`), "show COs with MRP approved" (`a3a66df2`), "fix select only one CO", "show list material same supplier".
- Đọc `d03091c7`: thêm filter `coNoList` bằng SQL **tham số hóa** (`ANY($$)`), subquery từ `mrp_bom` + `mrp_cust_ord_dtl`, đồng thời **sửa lỗi sinh khóa** `de_wo_no → de_ord_no` trong `generate-key.repository.ts`.
**Nhận xét tốt:** tuân thủ phân tầng (proto-first → service → BFF → FE), SQL tham số hóa, đổi nhỏ gọn (+25/−2 service). **Điểm cần cải thiện:** parse tham số lỏng (`params?.coNoList ?? params?.co_no_list`, chấp nhận cả mảng lẫn chuỗi phân tách bằng dấu phẩy, kiểu `any`) – vá nhanh thay vì chuẩn hóa ở hợp đồng proto; trộn fix không liên quan (generate-key) vào commit tính năng; không có test (mrp-service 0 test, mrp-fe 0 test [ĐX]).

### 3.5 WMS – Delivery / Outbound: import delivery monitoring, export, error Excel (05/2026) [ĐX] — **đóng góp có độ sâu kỹ thuật cao nhất**
- `saas-wms-service 6bb9b34a` (+543/−230), `01943c28` (+488/−185), các commit "rename column" (thực chất sửa `delivery.repository.ts` ~250 dòng), `a58d31b3`/`818fc113` ("change title export", `delivery-work-order-template.ts`).
- `saas-wms-bff 78dfb3ac`: `delivery-error-excel.ts` (99 dòng) tạo file Excel lỗi bằng ExcelJS trả base64 + `SaveDeliveryErrorRowRecipe`/`SaveDeliveryDataRecipe`; `db9978b5` hiển thị email thay vì id trong delivery history (gọi COM admin-user, +115).
- `saas-wms-fe 0be29be4`/`235634f6`: `DeliveryDetailForm.jsx`, `outboundApi.js`; `saas-protobuf 582ce741` thêm `mtrl_seq`.
- Đọc `delivery.repository.ts` (diff `6bb9b34a`): refactor từ nhiều `manager.query` rời rạc sang **một transaction** `persistPickUpItems` (`manager.transaction`): trừ tồn theo location → cộng tổng pick-up → bulk insert outbound lines (QueryBuilder + entity) → tách `invt_dtl` sau pick (key `MDFK`) → cập nhật trạng thái DO → ghi history. Thay interface tự khai báo bằng type sinh từ proto (`Partial<DeliveryItemSave>`), sinh `obNo` qua `ManageGenerateKeyService`.
**Nhận xét tốt:** chuyển sang **atomic transaction** cho nghiệp vụ xuất kho (rất quan trọng), dùng type từ proto, hàm nhỏ có tên rõ ràng (đúng `.cursor/rules` fn ≤20 dòng), xử lý luồng lỗi → file Excel lỗi cho người dùng, tách helper thuần (`pickUpRowsFrom`, `invGroupsFrom`, `mtrlTotalsFrom`).
**Rủi ro/điểm cần xem lại:**
1. `deductLocationInventory`: nếu không có dòng tồn nào đủ (`remainQty < 0` → `continue`; hết vòng lặp thì **không báo lỗi**) mà các bước sau vẫn insert outbound/ghi history → có thể **xuất kho mà không trừ tồn** (kiểm tra tồn có thể đã làm ở bước validate trước đó – cần xác nhận) [GĐ].
2. Hai commit lớn nằm ở nhánh không phải mainline (`01943c28`, `72dacc3d`, `dc5fc010` có `OnMainline=False`; bản tương đương `6bb9b34a` đã vào mainline) – lịch sử trùng lặp.
3. Commit message không phản ánh nội dung: "rename column" chứa thay đổi repository + service ~250 dòng.
4. Không có test: wms-service 0, wms-bff 1, wms-fe 0 [ĐX]; riêng logic trừ tồn đa bước rất cần test.

### 3.6 SEOYOUNG (khách hàng) – Specification, Warehouse + Location tree (04/2026) [ĐX]
- `saas-sy-fe d283df97` (+232/−17, popup cảnh báo thay đổi chưa lưu), `01ed099d`, `5e263edd` (+448/−73, trường `type` cho spec config; chưa vào mainline), `baeb33fb`.
- `6c788924` (commit tên "handle duplicate option name" nhưng **thực chất là Warehouse form + Location tree**: `WarehouseFormPage.tsx` +524, `WarehouseLocationTreePanel.tsx`, `user-warehouse-api.ts`; 11 file, +1.044/−124 gồm cả file sinh GraphQL).
- Một commit nhỏ `saas-sy-service 798ed955` sửa entity `specificationOption`.
- Còn sống nhiều nhất: `WarehouseFormPage.tsx` 342, `SpecificationFormPage.tsx` 269, `user-warehouse-api.ts` 55, `WarehouseLocationTreePanel.tsx` 54 → **~790 dòng, tỉ lệ sống cao nhất** (code sống trong dự án SEOYOUNG đang phát triển).
**Nhận xét:** bạn là một trong những người làm các màn hình master-data thật của SEOYOUNG (phần còn lại phần lớn là placeholder, theo giai đoạn 00). **Điểm yếu:** `SpecificationFormPage.tsx` bị chạm ≥ 5 lần liên tiếp và `WarehouseFormPage.tsx` >500 dòng trong một file → component quá lớn, khó test; commit message không khớp nội dung.

## 4. Đánh giá tổng hợp

### Điểm mạnh (có bằng chứng)
1. **Full-stack xuyên tầng**: làm được FE (React/Next/Webix) – BFF (NestJS GraphQL) – service (NestJS gRPC, Java legacy) – proto – DB SQL, đôi khi cả 4 repo trong một ngày (3.4). 14 repo được đụng tới – rộng hơn mức thông thường của một dev.
2. **Nghiệp vụ kho/vật tư**: Material Consumption, waiting-zone, đồng bộ tồn kho, pick-up/outbound – là phần khó và có giá trị.
3. **Chất lượng tốt ở mảng WMS Delivery**: transaction hóa, type từ proto, hàm nhỏ, xử lý lỗi hướng người dùng (Excel lỗi).
4. **Tích hợp liên hệ thống**: SSO Portal→WMS (JWT), COM admin-user từ WMS-BFF.
5. **Tuân thủ kiến trúc**: đi theo proto-first / phân tầng usecase-service; SQL tham số hóa.
6. **Tốc độ phản hồi**: nhiều "fix/…" nhỏ sát sau feature trong 1–3 ngày (03/2026, 05/2026).

### Điểm yếu / rủi ro (có bằng chứng)
1. **Không có test** cho bất kỳ phần nào bạn viết (các repo liên quan hầu như 0 test) [ĐX].
2. **Hygiene commit/nhánh**: 183 dòng thô chỉ còn 71 commit logic (phần chênh gồm cả stash và clone `draft/`/`MRP-old/`, không hoàn toàn là lỗi cá nhân); nhiều commit ở nhánh feature/`draft`/`MRP-old` không vào mainline; subject lặp lại ("rename column", "handle import delivery monitoring") và **lệch nội dung** (3.5, 3.6); commit lẫn lockfile/generated, lẫn refactor với logic.
3. **Commit quá lớn/khó review** (8a4dbdcf, 63518e4a, 6c788924, 6bb9b34a).
4. **Type an toàn chưa đồng đều**: `any`, chấp nhận nhiều định dạng tham số (3.4).
5. **Bề mặt hợp đồng**: một số sửa ở BFF/FE để "khớp" response thay vì chuẩn hóa ở proto (`83b49d65`).
6. **Công việc 03/2026 có tuổi thọ ngắn** vì rewrite 2026-04-22 (không phải lỗi cá nhân nhưng nên nhìn nhận).

### Bối cảnh cần công bằng
- Bạn không phải tác giả của hai bản rewrite 2026-04-22; chúng do `Dai Ho` thực hiện [ĐX]. Số liệu dòng/commit của bạn **không nên** đem so trực tiếp với nhóm rewrite.
- Hệ thống thiếu test/CI chạy test là vấn đề **của toàn dự án** (giai đoạn 00), không riêng bạn.

## 5. Gợi ý phát triển (dựa trên phát hiện)
1. Thêm test cho `persistPickUpItems` (trừ tồn thiếu, tách `invt_dtl`, rollback) – ưu tiên cao nhất.
2. Xác nhận/chặn trường hợp trừ tồn không khớp (3.5 mục 1).
3. Quy ước commit: 1 commit = 1 ý, subject đúng nội dung; không commit lockfile khi không đổi dependency; dùng cherry-pick/rebase có kiểm soát để tránh bản sao.
4. Chuẩn hóa tham số ở `.proto` (mảng `repeated string co_no_list`), bỏ `any`.
5. Tách `SpecificationFormPage.tsx`/`WarehouseFormPage.tsx` thành hook + component nhỏ.
6. Chủ động ghi lại thiết kế (Chat trace/ADR) cho các luồng saga bạn đụng tới (outbound, SSO).

## 6. Câu hỏi cần bạn làm rõ
1. *(Đã đóng – `Hao NH` là của bạn.)*
2. 12/2025–02/2026 bạn làm việc ở đâu (repo Accounting/clt-com loại trừ, việc khác, nghỉ)? Có muốn tôi phân tích riêng không?
3. Ngoài code: bạn có review MR, phân tích nghiệp vụ, hỗ trợ UAT/khách hàng, hướng dẫn thành viên? (git không ghi lại).
4. Có thể cung cấp danh sách MR/Jira task (SAAS-*) bạn phụ trách để đối chiếu với commit?
5. `deductLocationInventory` có được validate tồn ở bước trước không (BFF/FE/service)?
6. Bạn muốn bước tiếp theo là: (a) tổng hợp thành nội dung CV/kinh nghiệm dự án, (b) tự đánh giá hiệu suất (review cuối kỳ), hay (c) đào sâu từng mảng?

## 7. Dữ liệu gốc
Các tệp tạm (không thuộc repo, dùng để tái lập): `my_commits_raw.csv`, `my_commits_canon.csv`, `my_commits_logical.csv`, `my_survival.csv` trong thư mục scratchpad của phiên. Tái lập bằng `git log --all --no-merges --author='hao\.nh@' --numstat` trên từng repo.
