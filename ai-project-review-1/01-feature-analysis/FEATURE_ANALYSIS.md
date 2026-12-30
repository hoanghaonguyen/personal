# FEATURE_ANALYSIS — Phân tích tính năng nghiệp vụ CLT Office (phân hệ Kế toán + nền tảng dùng chung)

> Giai đoạn 01 (Feature analysis). Tiếp nối `../00-project-context/` (PROJECT_OVERVIEW, ARCHITECTURE_ANALYSIS, TECH_STACK, MODULE_CATALOG).
> Ngày khảo sát: 2026-11-29. Chưa có phần đóng góp cá nhân và chưa có nội dung CV (thuộc giai đoạn 02, 03).

## 0. Phạm vi và phương pháp

**Phạm vi.** 7 nhóm module, 50 tính năng (xem bảng ở §1), bao phủ toàn bộ phân hệ kế toán và các dịch vụ dùng chung mà phân hệ này phụ thuộc. Mỗi tính năng được truy vết từ FE → BFF → proto → service → repository/SQL → bảng DB. Tính năng quy mô lớn dùng đủ 12 mục (mục đích, yêu cầu, luồng người dùng, FE, BE, API, DB, phân quyền, quyết định kỹ thuật, lỗi/edge case, test, thách thức); tính năng nhỏ dùng bản gọn.

**Cách thực hiện và mức độ tin cậy.**
- 7 agent đọc code song song (mỗi nhóm một agent), ghi kết quả từng tính năng một. Sau đó mình **tự kiểm chứng ngẫu nhiên** các khẳng định nặng ký bằng `grep`/đọc trực tiếp (kết quả ở §2). Những khẳng định chưa kiểm chứng vẫn mang nhãn của agent.
- Test được đếm bằng regex trên `it(`/`test(`; có thể sót `it.each`. **Không chạy bộ test nào**, nên không có số coverage và không kết luận được "test đang xanh".
- Không truy cập DB thật; mọi nhận định về bảng/cột lấy từ SQL trong repository, `saas_template_acc.sql`, migration và entity.
- Yêu cầu nghiệp vụ chỉ lấy từ spec/plan/legacy analysis hoặc validation thấy trong code. Chỗ không có spec ghi "không có spec"; quy tắc suy từ code ghi "suy ra từ code". **Không bịa yêu cầu.**

**Định nghĩa trạng thái** (áp dụng nghiêm ngặt, nên rất ít tính năng đạt "Hoàn chỉnh"):

| Nhãn | Tiêu chí |
|---|---|
| **Hoàn chỉnh (đã xác minh)** | Đủ các tầng; đường đọc/ghi có logic thật (không stub); có test cho logic; không có TODO chặn |
| **Một phần** | Thiếu tầng, có TODO/FIXME trên đường chính, spec có mục chưa làm, hoặc thiếu test ở logic lõi. Có liệt kê phần thiếu |
| **Chưa xác minh** | Không mở đủ code để kết luận (nêu lý do) |
| **Chỉ có kế hoạch** | Có spec nhưng chưa tìm thấy code |

> ⚠️ Lưu ý khi đọc nhãn: **"Một phần" ở đây thường nghĩa là "chạy được nhưng còn nợ test/TODO/spec", không nghĩa là "chưa dùng được".** Chỉ 1 tính năng (Điều chuyển CCDC) đạt "Hoàn chỉnh" vì cũng là tính năng được truy vết sâu nhất; phần lớn tính năng khác có thể cũng đủ chức năng nhưng chưa đủ bằng chứng test để dán nhãn này.

## 1. Bảng tồn kho tính năng (high-level inventory)

Số liệu hệ thống (đếm trực tiếp): 126 domain proto, 689 RPC, 125 thư mục domain service, 122 controller BFF (761 route REST), 123 thư mục feature FE, 334 file test BE, 319 file test FE. Với 120/121 controller BFF, đường dẫn gốc xuất hiện trong mã FE (chỉ `health` là không): đây là tín hiệu thô rằng FE có gọi, chưa chứng minh từng route đều được dùng.

Phân bố trạng thái (đếm từ bảng bên dưới, 50 dòng, 50 ID khác nhau): Một phần: 46 · Chưa xác minh: 2 · Một phần / chưa xác minh đủ: 1 · Hoàn chỉnh (đã xác minh): 1

| Nhóm | ID | Tính năng | Trạng thái | Ghi chú |
|---|---|---|---|---|
| G1 | G1-3 | RBAC menu/role/button + guard từng tầng | Một phần | Menu/button RBAC chỉ thực thi ở com-bff + FE; hành động nghiệp vụ ACC KHÔNG có kiểm tra quyền ở acc-bff/acc-service |
| G1 | G1-1 | Đăng nhập/refresh/reset/device trust | Một phần | Backend đầy đủ + test dày; UI OTP device trust chỉ ở com-fe, không có trong host-fe/acc-fe |
| G1 | G1-2 | Tạo tenant & provisioning ACC | Một phần | Outbox -> Kafka -> clone schema; bỏ message sau MAX_ATTEMPTS không DLQ, test mỏng (1 it) |
| G1 | G1-4 | Ngữ cảnh request (corp/prdno/lang) | Một phần | Header FE->BFF->service xác minh; allow-list chưa mở |
| G1 | G1-5 | Thông báo | Một phần (sơ bộ) | Cấu trúc đủ kênh; quyền nút deferred; chưa đọc worker |
| G1 | G1-6 | User/audit/tỷ giá/HRM/file/lang | Một phần (sơ bộ) | Đã định vị code; chưa đọc logic |
| G2 | G2-1 | Vòng đời chứng từ dùng chung | Một phần | Hợp đồng list/save/delete(preview+force) dùng chung; adjacent/has-data-after KHÔNG dùng chung; sales-slip save không gọi guard khóa sổ |
| G2 | G2-2 | Dựng bút toán AC_GNR_SLIP_T | Một phần | 1 dòng grid -> 2 dòng sổ (DEB_CRD 3/4) rõ ràng; làm tròn bằng số JS (float) |
| G2 | G2-3 | Đánh số chứng từ | Một phần | resolveVoucherNo (FOR UPDATE, độ dài 20/50) và renumber transactional khá chắc; voucher-renumber.service không có spec; FE chưa đọc |
| G2 | G2-4 | Khóa sổ và kỳ kế toán | Một phần | Cơ chế khóa có log và khóa lạc quan; nghi lỗ hổng: sales-slip save, tool-acquisition không gọi guard; assertInOpenPeriod ít dùng |
| G2 | G2-6 | Đánh giá lại ngoại tệ | Một phần | TODO(NC-2): guard đã kê khai thuế khi xóa chưa làm; spec còn Draft |
| G2 | G2-7 | Kết chuyển lãi lỗ | Chưa xác minh | Đủ tầng, 14 test, không có spec.md (chỉ legacy analysis); chưa đọc engine/writeSlip |
| G2 | G2-5 | Chứng từ khác | Chưa xác minh | Đủ tầng + guard khóa sổ/kỳ; chưa mở FE/spec |
| G2 | G2-8 | Kết chuyển số dư cuối năm / cash-out-exchange-rate / fx-period-guard | Một phần | closing-carryforward nằm trong opening-balance, TT88 UNIMPLEMENTED, không có spec.md; cash-out/fx guard có test |
| G3 | G3-3 | Hệ thống TK / TK ngầm định / TK kết chuyển | Một phần | COA đủ tầng + 35 test; chuyển TK khi cha có dữ liệu (MSG_10850) trả TRANSFER_NOT_IMPLEMENTED; default-account và transfer-account không có test |
| G3 | G3-5 | Khung import Excel + import cụ thể | Một phần | Khung common-fe chạy, 23 màn FE; thiếu test cho Panel và 4 import (item, opening-*); 2 spec nhap-excel còn Draft |
| G3 | G3-1 | item / item-group / item-unit | Một phần | 24 RPC đủ tầng nhưng item, item-unit 0 test; item.service 1392 dòng; trùng RPC đơn vị tính |
| G3 | G3-2 | partner / partner-class / tra MST / merge | Một phần | 35 test (import, employee-object, merge helper); CRUD chính, partner-class, tax-lookup không test; TODO CORP_CODE ở partner.service.ts:127 |
| G3 | G3-4 | Số dư đầu kỳ (balance/inventory/construction/wip) | Một phần | 19 RPC opening-balance, 21 test; TT88 UNIMPLEMENTED; import/generate không test; 3 spec 003 còn Draft |
| G3 | G3-6 | bank, bank-account, company, organization, employee | Một phần | Đủ tầng cho bank-account/company; organization/employee chỉ Get+Create; logic chưa đọc |
| G3 | G3-7 | cost-object, expense-*, investment-project, construction, cost-period | Một phần | Chỉ cost-object có test (19); các domain khác 0 test; logic chưa đọc |
| G3 | G3-8 | tax-rate ... acc-common | Một phần | Chỉ acc-common có test (5); formula-setting 11 RPC không test; logic chưa đọc |
| G4 | G4-8 | Tiền gửi có kỳ hạn end-to-end | Một phần | Code đủ 4 tầng + ~125 test; còn: migration 1791400000000 bị gỡ khỏi MR (commit 8e437af), 2 dạng AC_TERM_DEPOSIT_T, lọc NH/cột "số sổ đã tất toán" chưa làm, lối tắt `?termDeposit=1` không có nút gọi |
| G4 | G4-4 | Chi tiền gửi (bank-payment, B40) | Một phần | Đủ tầng + 89 test BE; Task 21 (E2E/so khớp legacy) chưa có bằng chứng; vài TODO FE; ngoài phạm vi: CMS fee, Habiro, MSG_80041, in |
| G4 | G4-6 | Danh sách thu/chi tiền gửi | Một phần | Dispatcher xoá lô đủ 7 loại; `CheckBankCashLedger` FE chưa nối; tasks.md không cập nhật; chỉ 8+13 test |
| G4 | G4-5 | B10 / B20 / B50 / S70 | Một phần | B10, B20 có test dày (81/92); B50 (9 test) và S70 (9 test) thiếu test service; doc-comment B20 lỗi thời |
| G4 | G4-1/2 | Phiếu thu / chi tiền mặt + import Excel | Một phần | CRUD có test; import thu có 4 TODO(import) chưa chốt + 0 test quy tắc import; chi import có 46 test |
| G4 | G4-3 | Sổ quỹ & DS thu/chi tiền mặt | Một phần | Đủ tầng; BE không có spec; C40 xoá thiếu audit log |
| G4 | G4-7 | Sổ tiền gửi NH & bảng kê số dư NH | Một phần | Đủ tầng + PDF; chỉ 3 test BE, 0 test FE |
| G5 | G5-3 | Hóa đơn đầu vào (P60) | Một phần | `purchasing-invoice` đầy đủ (journal/FX/dup/cascade, 113 test) nhưng `purchase-invoice` cũ không có journal & không test; ledger SDD còn C1/C3 + Important chưa xác nhận đã xử lý |
| G5 | G5-1 | Chứng từ mua hàng | Một phần | TODO MSG_6886 TGXK còn mở thật; comment TODO service:1921 đã lỗi thời (cảnh báo xóa đã làm) |
| G5 | G5-5 | Chứng từ bán hàng | Một phần | Không có service.spec cho save; 8 bug CTBH-BUG chưa rõ đã fix; PDF đề nghị thanh toán qua BFF, không qua RPC |
| G5 | G5-2 | Mua dịch vụ + mua không hóa đơn | Một phần / Chưa xác minh đủ | Không có test backend; delete truyền `findReferencedSlipNos` rỗng; mua không hóa đơn là báo cáo Mẫu 02/TNDN |
| G5 | G5-6 | Hóa đơn đầu ra, đơn bán, DS bán | Một phần | Hệ mới KHÔNG phát hành HĐĐT (chỉ đọc E_INVO_STATUS); spec đơn bán chỉ là spec-draft; ds-ban-hang spec rỗng |
| G5 | G5-7 | Công nợ phải thu/phải trả | Một phần | Lõi ar-allocation/debt-offset test tốt; payable-summary(-admin), sales-summary không có spec; admin = nhóm theo Công trình |
| G5 | G5-4 | DS mua hàng/hóa đơn đầu vào | Một phần | Xóa không có bước check riêng: dòng hợp lệ bị xóa ngay ở lần gọi đầu |
| G5 | G5-8 | Phân bổ CK/phí, thuế dòng | Một phần | Bán hàng không có RPC phân bổ chiết khấu; 2 nơi phân bổ phí |
| G6 | G6-1 | Điều chuyển CCDC (tool-transfer) | Hoàn chỉnh (đã xác minh) — nhưng còn nợ audit log (release gate T092) | 13 RPC/15 route, ~152 test BE + 12 file test FE helper; S16 lệch legacy có công tắc |
| G6 | G6-2 | Ghi tăng / Điều chỉnh / Ghi giảm CCDC | Một phần | Điều chỉnh (60 test) và Ghi giảm (86 test) tốt; Ghi tăng chỉ 3 test BE, không test validator/create/import |
| G6 | G6-3 | Phân bổ CP CCDC / Nhóm CCDC / Sổ CCDC | Một phần | Phân bổ 73 test calc/list nhưng không test Save/Preview; nhóm CCDC và sổ gần như không test |
| G6 | G6-4 | Tài sản cố định | Một phần | Khấu hao/ghi giảm/đánh giá lại nhiều test; ghi tăng 0 test BE; nhóm/báo cáo gần như không test, không thấy spec |
| G6 | G6-5 | Chi phí trả trước | Một phần | Đủ tầng, không TODO; chỉ 27 test BE, FE phân bổ/sheet 0 test |
| G6 | G6-6 | Xây dựng & giá thành | Một phần | standard-cost đã code đủ nhưng tasks.md lỗi thời (31 task mở); cost-transfer/cost-period 0 test; circular-80 chỉ là module hỗ trợ |
| G7 | G7-7 | Khuôn màn báo cáo dùng chung (trial-balance) | Một phần | Khuôn nhất quán (applied-filter, queryKey, PDF server, Excel client); phân trang trong bộ nhớ ở trial-balance, Excel lặp N lần cả truy vấn; trigger EXCH_MNGSUM chỉ phục vụ báo cáo quỹ/ngân hàng |
| G7 | G7-1 | Nhật ký chung & sổ cái | Một phần | general-journal không có test nào; trial-balance thiếu spec 006 |
| G7 | G7-3 | Báo cáo tài chính (B01/B02/CF/Notes/Formula) | Một phần | Logic thật, nhiều test; SoFP golden `it.skip`, formula-setting không test |
| G7 | G7-2 | Sổ chi tiết | Một phần | account-ledger-kr & ledger-by-statistic-indicator không test service; lệch FR-008 queryDate |
| G7 | G7-4 | Thuế (VAT, kê khai, TNCN) | Một phần | Test dày (42-64/domain); thiếu spec ACTX10200000/TNCN-05; migration TaxPayrollTarget không rollback |
| G7 | G7-5 | In ấn & xuất Excel | Một phần | 1 RPC PrintReport, switch ~58 mã; 29 BFF controller có PDF; nhiều sổ chỉ có Excel |
| G7 | G7-6 | Dashboard kế toán | Một phần | Backend chỉ lưu pref; widget gọi API báo cáo (~20 call); không có spec.md |


## 2. Phát hiện xuyên suốt đã được kiểm chứng trực tiếp

Các mục dưới đây vượt ra ngoài từng tính năng và đã được **tự đọc/grep lại trên source** (không chỉ dựa vào báo cáo agent). Mỗi mục ghi mức chắc chắn.

### 2.1 Phân quyền theo menu/role không được thực thi ở tầng ACC phía server — mức chắc chắn: cao
- `acc-bff` không có guard hay decorator kiểm quyền nào (`grep PermissionGuard|checkUserPermission|RolesGuard|@Roles` trên `clt-accounting/acc-bff/src` → rỗng); chỉ có `RestAuthGuard` xác thực JWT.
- `acc-service` chỉ dùng JWT để chọn schema tenant và mở transaction; bảng `AC_MENU_USER_GROUP` chỉ xuất hiện trong code provisioning (`company-provision.constants.ts`, `company-provision.repository.ts`, `tables.constants.ts`) và không dùng để chặn RPC.
- Quyền thực thi ở `com-bff` (`PermissionGuard` gọi `PermissionService.checkUserPermission`), và `PermissionGuard` có cờ **`bypass` tạm thời** cho một số màn admin (`clt-com/com-bff/src/common/guards/permission.guard.ts:23-27`), cùng guard ở FE (`RequireMenuAccess`).
- **Hệ quả:** một token hợp lệ có thể gọi thẳng REST của ACC mà không bị chặn theo quyền menu/button. Đây là rủi ro bảo mật cần PO/Tech lead quyết định mức chấp nhận.

### 2.2 Khóa sổ không được thực thi đồng nhất ở lúc lưu chứng từ — mức chắc chắn: trung bình-cao
- Helper chung `assertNotLocked`/`assertInOpenPeriod` (`slip-common/book-lock.ts`) được gọi trong khoảng 22 domain (bank-payment/receipt/customer-receipt/vendor-payment, cash-receipt/payment, other-slip, tool-transfer/adjustment/cost-allocation, fixed-asset-depreciation/disposal/revaluation, construction-*, profit-loss-carryover, term-deposit-settlement…). Một số domain khác dùng `isBooksLocked` của `SlipBlockRepository` (purchasing-invoice, service-purchase, tool-disposal).
- **`sales-slip` là trường hợp đã đọc kỹ:** `saveSalesSlip` (`sales-slip.service.ts` từ dòng 552) **không** kiểm tra khóa sổ; khóa sổ chỉ xuất hiện ở RPC preflight `validateSalesSlipEdit` (dòng ~420, dành cho phiếu đã có) và guard xóa (dòng ~1049). `assertDates` (`slip-support.ts:260`) chỉ kiểm định dạng ngày và `SLIP_DT >= WRITE_DT`. Không có chặn chung ở interceptor/guard. Việc **tạo mới** một phiếu bán hàng vào kỳ đã khóa không bị service chặn; chưa kiểm tra FE có chặn theo ngày hay không.
- Quét 78 domain có RPC ghi: các domain **không** có bất kỳ tham chiếu khóa sổ/kỳ nào trong file domain gồm `tool-acquisition`, `prepaid-expense`, `prepaid-expense-allocation`, `purchase-invoice`, `construction-common-cost-allocation`, `standard-cost-construction`, `voucher-renumber`, `opening-*` (một số trong đó có thể không phải chứng từ hạch toán nên không cần khóa; chưa phân loại từng cái).
- ⚠️ Giới hạn của phép quét: nó khớp theo tên (`bookLockRepo`, `isLocked(`…), nên `sales-slip` bị tính nhầm là "có tham chiếu". Danh sách "không có" đáng tin hơn danh sách "có".

### 2.3 Mật độ test không đều; nhiều domain lõi không có spec cùng thư mục — mức chắc chắn: cao
- 41/125 domain service không có `*.spec.ts` trong thư mục domain. Đã kiểm tra thêm là không thấy test nhắc tới ở nơi khác cho: `item` (24 RPC, `item.service.ts` 1.392 dòng, 0 spec), `default-account`, `transfer-account`, `item-unit`, `fixed-asset-acquisition`, `purchase-invoice`, `service-purchase`, `general-journal`, `tax-rate`, `formula-setting`, `construction-cost-transfer`, `cost-period`, `tool-category`.
- `statement-of-financial-position.golden.spec.ts:6` là **`it.skip`** ("matches legacy RS3 totals for template tenant"), tức là chưa có bài so khớp số liệu với legacy cho báo cáo cân đối kế toán.
- `sales-slip` có 6 file spec (cktm, import, purcsale, delete, mappers) nhưng **không có `sales-slip.service.spec.ts`**, tức là logic lưu/sửa chính của phiếu bán hàng không có test đơn vị.
- Ngược lại, `tool-transfer` có khoảng 152 test BE (đếm lại `it(`/`test(`), `tool-disposal` 86, `tool-adjustment` 60.

### 2.4 Hai màn hóa đơn đầu vào song song — mức chắc chắn: cao
- `purchase-invoice` (3 file, 0 spec) có comment trong code: *"Journal generation and the account-flag validation are not here yet"* (`purchase-invoice.service.ts:34-38`), tức là chỉ là "structural port" của màn `P60`.
- `purchasing-invoice` (7 file, 2 spec) là bản đầy đủ hơn, có dựng bút toán (`purchasing-invoice-journal.ts`). Chưa xác định rõ FE đang dùng màn nào ở từng luồng; cần xác nhận với team trước khi mô tả.

### 2.5 Tiền gửi có kỳ hạn: trạng thái triển khai chưa thống nhất giữa code, ledger và DB — mức chắc chắn: cao (về sự lệch), thấp (về hiện trạng DB thật)
- Các migration `1791400000000-TermDepositSettlement.ts`, `1791500000000-OpeningTermDepositDetail.ts`, `1791600000000-TermDepositReasonSeed.ts` **có trong cây**; agent đọc SDD ledger thấy ghi "đã gỡ khỏi MR (commit 8e437af) và chỉ áp dụng cho `acc_sambu`" nên trạng thái trên `develop` và DB thật chưa biết.
- `AC_TERM_DEPOSIT_T` **không có** trong `saas_template_acc.sql` (0 lần xuất hiện), nên tenant mới provision sẽ thiếu bảng nếu migration không được chạy.
- Màn danh sách thu/chi tiền gửi **chỉ đọc** query `?termDeposit=1` (`bank-deposit-ledger-list/index.tsx:51-56`); không tìm thấy chỗ nào trong FE tạo ra tham số này, nên điểm vào "Thu tiền gửi lãi suất" qua dropdown cần xác nhận hoạt động thế nào.
- Journal 80410/80420, `IN_OUT_CD='17'`, `B10T` và các helper `isTermDepositSettlement`/`settlementSlipPredicate`/`TERM_DEPOSIT_SETTLEMENT_SLIP_TYPE` **đều có trong code** (`cash-bank-profile.ts`, `term-deposit-settlement.profile.ts`, `term-deposit-settlement.service.ts`, `bank-cash-ledger.service.ts`, `bank-receipt.service.ts`).

### 2.6 Hóa đơn điện tử và Firmbanking chưa được tích hợp ở hệ mới — mức chắc chắn: cao
- `acc-service/src` không có HTTP client gọi ra ngoài; không có `bkav`; `AC_EINV_H_T` chỉ là hằng tên bảng (`tables.constants.ts:279`); `E_INVO_STATUS` **chỉ được đọc** (để khóa sửa/xóa), không có chỗ nào ghi.
- Firmbanking chỉ hiện diện dưới dạng guard `hasFirmBankTransfer` cảnh báo `FIRMBANK_REFERENCED` khi xóa chứng từ. Các tích hợp này chỉ tồn tại ở legacy.

### 2.7 Báo cáo: phân trang và sắp xếp trong bộ nhớ, mỗi RPC một transaction, không có timeout — mức chắc chắn: cao (hiện tượng), thấp (tác động hiệu năng, chưa đo)
- `trial-balance.service.ts:~262-288` tải toàn bộ kết quả, `sort()` rồi `slice(skip, skip+take)` trong bộ nhớ. Theo G7, Excel client lặp `pageSize=100` nên chạy lại toàn bộ CTE nhiều lần.
- `UserContextInterceptor` mở một transaction cho mỗi RPC (kể cả RPC chỉ đọc); `grep statement_timeout` trên `acc-service/src` → rỗng. Pool tối đa 3 kết nối/tenant.
- Trigger `AC_EXCH_MNGSUM` chỉ phục vụ báo cáo quỹ/ngân hàng (bank-book, bank-balance-statement, cash-balance), không phục vụ trial-balance hay income-statement (theo G7; chưa tự đối chiếu).

### 2.8 Độ chính xác số học chưa đồng nhất — mức chắc chắn: thấp (cần xác minh)
- Cột số tiền trong DB là `DECIMAL(21,6)` (theo G2); proto truyền tiền dưới dạng `string`. `slip-common` **không import `decimal.js`** (grep); `journal-lines.ts` và `slip-calc.ts` có dùng `Number(`; engine kết chuyển lãi lỗ dùng Decimal (theo G2); `trial-balance` dùng BigInt scaled. `fixed-asset-acquisition.calcAmounts` làm tròn bằng `Math.round` trong khi khấu hao dùng `Decimal` (theo G6, chưa tự đọc lại).
- Chưa đo sai lệch thực tế; đây là điểm nên kiểm tra bằng test thuộc tính (property test) trước khi khẳng định có lỗi làm tròn.

### 2.9 Spec và code lệch pha — mức chắc chắn: cao
- `gia-thanh-tieu-chuan-cong-trinh/tasks.md`: 31 task còn mở, 18 đã xong (đếm `- [ ]`/`- [x]`), trong khi code đã có đủ list/save/delete/import → `tasks.md` nhiều khả năng lỗi thời.
- Nhiều spec còn `Draft` dù code đã chạy (nhap-excel-doi-tac, THCP, 3 spec nhap-so-du-ban-dau theo G3). Một số tính năng **không có `spec.md`** (kết chuyển lãi lỗ, kết chuyển số dư cuối năm, trial-balance, dashboard chỉ có mockup HTML, các màn B02/ACRP80180000/ACTX10200000/TNCN-05).
- Hệ quả: không thể dùng "spec Done" làm tiêu chí hoàn thành; phải đối chiếu từng tính năng với code.

### 2.10 Các lỗ hổng chưa làm / chưa nối đã thấy trong code
| Vị trí | Nội dung | Đã kiểm chứng |
|---|---|---|
| `chart-of-accounts.service.ts:293` | Thêm TK con dưới TK cha đã có phát sinh/số dư trả `TRANSFER_NOT_IMPLEMENTED` (luồng chuyển tài khoản MSG_10850 chưa làm) | ✅ đọc trực tiếp |
| `opening-balance.service.ts:2108` | `ACCT_TYPE_88_NOT_SUPPORTED` (TT88 chưa hỗ trợ) | ✅ |
| `partner.service.ts:~127` | TODO: chỉ lọc `CORP_CODE`, không lọc `MEMB_BUSNPERS_NO` vì một `CORP_CODE` gắn nhiều `MEMB_BUSNPERS_NO` → dữ liệu có thể lẫn giữa pháp nhân | ✅ đọc comment |
| `purchase-slip.repository.ts:670` và `purchase-slip.service.ts:1921` | TODO MSG_6886 (TGXK đích danh) chưa xử lý; TODO MSG_6590/MSG_6098 (cảnh báo xóa) chưa nối (agent cho rằng một phần đã làm qua `findDeleteWarnings` nhưng mình chưa xác minh được) | ✅ comment; ⚠️ mức độ đã làm |
| `fx-revaluation.service.ts:1181` | `TODO(NC-2)`: chặn xóa khi đã kê khai thuế, chờ BA | theo G2 |
| `cash-receipt-import.*` | 4 `TODO(import)` chờ PO duyệt, 0 test quy tắc import | ✅ đếm 4 TODO |
| `tax-lookup.service.ts` | Tra MST trả `null` cả khi API lỗi → người dùng không phân biệt "không tìm thấy" và "dịch vụ lỗi" | ✅ |
| `circular-80` | Chỉ có `circular-80.module.ts` (không controller/service); màn kê khai ACTX20150000, ACTX10200000 chưa migrate | ✅ `ls` |
| Đăng nhập device trust (OTP) | Màn nhập OTP chỉ có ở com-fe; host-fe/acc-fe không xử lý `otpSessionId`/`hwidHash`; mặc định `deviceTrustEnabled=false` | theo G1 [Giả định về hậu quả] |
| Provisioning tenant | Consumer bỏ message sau `MAX_ATTEMPTS`, không có DLQ; test chỉ có 1 `it` | theo G1 |
| Điều chuyển CCDC | Audit log (Constitution IV) hoãn có chủ đích, release gate T092 | theo G6 / plan.md:175 |

## Hướng dẫn đọc các phần tiếp theo

Mỗi module dưới đây gồm: bảng tổng hợp nhóm, các tính năng (12 mục hoặc bản gọn), và mục "Chưa rõ / không xác minh được". Đường dẫn proto đã được chuẩn hóa (thư mục thật dùng gạch dưới, ví dụ `tool_transfer`). **Độ tin cậy của trích dẫn `file:dòng`** (đã kiểm tra bằng script sau khi ghép): trong 208 tham chiếu khác nhau, 156 trỏ tới dòng nằm trong phạm vi file. Đọc thử 14 mẫu: 13 khớp đúng nội dung được mô tả (ví dụ `permission.guard.ts:23`, `fx-revaluation.service.ts:1181`, `cash-bank-profile.ts:191`, `bank-payment.controller.ts:30`); 1 mẫu trỏ nhầm file do trùng tên giữa BFF và service. 12 tham chiếu vượt quá độ dài file và 40 tham chiếu không phân giải được vì agent viết tắt tên file (`index.tsx`, `service.ts`, `plan.md`, `spec.md`, `rules.ts`…) — với các trích dẫn viết tắt này hãy coi dòng số chỉ là gợi ý và tìm lại theo ngữ cảnh. Các khẳng định nặng ký đã được mình tự đọc lại ở §2 thì đáng tin hơn các trích dẫn rời rạc trong từng module. Số dòng cũng có thể lệch nếu source thay đổi sau ngày khảo sát (2026-11-29).


## 3. Nền tảng dùng chung (đăng nhập, tenant, phân quyền, thông báo)

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|----|-----------|-----------|----------------|
| G1-3 | RBAC menu/role/button + guard từng tầng | Một phần | Menu/button RBAC chỉ thực thi ở com-bff + FE; hành động nghiệp vụ ACC KHÔNG có kiểm tra quyền ở acc-bff/acc-service |

(Bảng đầy đủ nằm ở cuối mục này.)

---

### G1-3 Phân quyền menu/role/button (RBAC) và guard từng tầng — Một phần
**Phạm vi code:**
- proto: `clt-com/com-proto` (access-permission / access-role / access-menu — chưa mở file proto, chỉ theo client gọi)
- service: `clt-com/com-service/src/module/{access-menu,access-roles,access-role-buttons,menus,buttons,menu-buttons,roles}`
- BFF: `clt-com/com-bff/src/common/guards/{auth,permission,cross-tenant,platform-operator}.guard.ts`, `common/config/permission-map.ts`; `clt-accounting/acc-bff/src/auth/{rest-auth.guard,jwt-auth.service}.ts`
- FE: `clt-accounting/acc-fe/src/components/layout/{RequireAuth,RequireModuleGroup,RequireMenuAccess,RequireCompanyManagementAccess}.tsx`, `hooks/useMenuPermissions.ts`, `lib/http.ts`, `constants/buttonCodes.ts`
- spec: chưa đọc (không nằm trong ngân sách; xem mục 2)

**1. Mục đích.** Mỗi công ty (tenant) chỉ thấy module/menu CLT cấp (`com_acc_mnu`), mỗi role trong tenant chỉ dùng menu/nút được gán (`com_acc_role`, `com_acc_role_btn`).

**2. Yêu cầu nghiệp vụ.** Chưa đọc spec RBAC trong acc-spec-kit — [Giả định] quy tắc dưới đây là suy ra từ code. Quy tắc suy ra: super admin (scope `SUPER_ADMIN` / tenant nền tảng CLT-CLV) bỏ qua; module hết hạn bị từ chối kể cả khi role còn grant; quyền nút = OR trên mọi role của user.

**3. Luồng người dùng.** `routes/index.tsx:79` `RequireModuleGroup` (nhóm module bật trong `com_acc_mnu` + còn hạn) -> `:106` `RequireAuth` (chỉ chế độ standalone; ở MF/host do shell portal lo) -> `:114` `RequireMenuAccess` (path phải có trong menu role actFlg=true VÀ nằm trong menu tenant đã đăng ký; sai -> `/403`; đọc quyền lỗi -> `MenuAccessErrorNotice` có retry chứ không 403).

**4. Frontend.** `useMenuPermissions.ts` gộp `useRoleMenuPermissions` + `useTenantMenuGrants` (React Query). `isSuperAdminScope` bỏ qua cổng (`useMenuPermissions.ts:~85`). `http.ts:201` tự gắn header `x-menu-url` theo route hiện tại. `BTN_CODE` (`constants/buttonCodes.ts`) chỉ 6 mã và chỉ dùng trong `services/api/admin/{roles,users,employees}.ts`, `currencies.ts`, `notification-*.ts`. Không tìm thấy hook ẩn/hiện nút theo role cho màn kế toán (grep `useButtonPermission|usePermission|roleButton` trong acc-fe/src: 0 kết quả).

**5. Backend.** `AccessMenuService.checkUserPermission` (`access-menu.service.ts:118`): bypass nếu `isPlatformTenant` hoặc schema COM -> kiểm `public.com_acc_mnu` (có sở hữu + `use_flg`) -> `findExpiredModule` -> `com_usr_role` -> `com_acc_role.act_flg` -> nếu có `buttonCode` thì `com_acc_role_btn.use_flg` (OR qua role). `assertAnyMenuAccess` (`:107`) dùng trong `admin-users/grpc-admin-user.controller.ts:185-308` (kiểm lần hai ở service cho các RPC user).

**6. API.** `com-bff` `AuthGuard` + `PermissionGuard` đăng ký APP_GUARD (`com-bff/src/app.module.ts:254-260`); `PermissionGuard` tra `PermissionMap` theo TÊN HANDLER (không phân biệt hoa/thường), lấy `url` từ query/body/`x-menu-url`, nút từ `x-button-code` -> `AccessPermissionGrpcService.check` -> RPC check của com-service. `PlatformOperatorGuard` (`menus.controller.ts:32,60-97`): chỉ `scope==='SUPER_ADMIN'`. `CrossTenantGuard`: chặn `coCds` với non-SUPER_ADMIN (notification admin). REST FE: `access-roles/{role,company,tenant-menus}` (`access-roles.controller.ts:36-69`).

**7. Bảng DB.** `public.com_acc_mnu`, `public.com_mnu`, `<schema>.com_usr_role`, `<schema>.com_acc_role`, `<schema>.com_acc_role_btn`, bảng buttons (`buttonRepository`, `btnCd`).

**8. Xác thực/phân quyền — THỰC THI Ở TẦNG NÀO (kết luận chính).**
- Quyền menu/role/button (RBAC thật) chỉ có hiệu lực ở: (a) com-bff `PermissionGuard` cho endpoint COM; (b) FE `RequireModuleGroup`/`RequireMenuAccess`/sidebar; (c) com-service cho vài RPC admin-user.
- acc-bff: chỉ có `RestAuthGuard` global (APP_GUARD, `app.module.ts:266`) = xác thực JWT RS256, `payload.type==='access'`, có `exp` (`jwt-auth.service.ts`); `@Public()` bỏ qua. XÁC NHẬN không có menu/role/button guard: grep `x-menu-url|x-button-code` trong acc-bff/src chỉ ra `session-identity.spec.ts`; grep `permission` không có guard nào. Chỉ `bank` gọi com-service (danh mục ngân hàng).
- acc-service: `UserContextInterceptor` (`user-context.interceptor.ts:56-110`) chỉ lấy `usrCoCd`/`usrId`/`x-corp-code`/`x-prdno` để chọn schema + transaction; `GrpcJwtGuard` global chỉ xác thực token. Quyền legacy `AC_MENU_USER_GROUP`/`SY_MENU_USER` chỉ được seed khi provision (`company-provision.constants.ts`) và purge; KHÔNG được đọc để chặn RPC. Thông báo `en.ts:477` ("no permission for the requested menu. Menu code: TDSA10300000") chỉ là chuỗi dịch, không thấy chỗ ném.
- => Một user có token hợp lệ của tenant có thể gọi trực tiếp REST acc-bff (ví dụ tạo/xóa phiếu) dù role không được cấp menu/nút đó; chặn chỉ ở UI. Đây là khoảng trống bảo mật/phân quyền lớn.

**9. Quyết định kỹ thuật.** Khóa `PermissionMap` theo tên handler cũ GraphQL (không theo route); thiếu key => cho qua (`permission.guard.ts:23`); cờ `bypass: true` TẠM cho 5 màn admin (xem ghi chú đầu `permission-map.ts` dòng 4-26) và `listUserDevices/unlockUser/getSecurityPolicy/...` (`:120-129`); notification cố ý để vắng key để khỏi bị check nút (`:156`). `RequireModuleGroup` chốt quyết định một lần mỗi mount.

**10. Lỗi/edge.** Thông điệp 403 từ `reason` của check: "Company does not own this module/menu", "Module/menu disabled by CLT admin", "<module> has expired…", "User has no role assigned", "This menu is not assigned to your role", "Unknown button code", "This button is not assigned to your role". `PermissionGuard` fail-open khi `!user` hoặc không có rule; thiếu `x-menu-url` -> 403 "Missing menu url context".

**11. Test.** com-service: `access-menu-module-validity.service.spec.ts` (4 `it`), `access-role-button-menu-check.spec.ts`, `access-role-validity.service.spec.ts`, `menu-role.controller.spec.ts`, `menu-role.service.spec.ts`, `provision-default-role.service.spec.ts`. com-bff guards: chỉ `session-identity.spec.ts` — KHÔNG có spec cho `permission.guard`, `cross-tenant`, `platform-operator`. acc-fe: `components/layout/__tests__` chỉ `findMenuLabelByPath.test.ts`; không test `RequireMenuAccess/RequireModuleGroup` (chưa tìm test ở nơi khác — hạn chế).

**12. Thách thức & đề xuất.** (1) Thêm guard quyền ở acc-bff (hoặc gọi `checkUserPermission` qua com-service) cho route ACC — hiện chỉ ẩn ở UI. (2) `PermissionGuard` fail-open cho handler thiếu rule và `bypass` tạm thời -> chuyển default-deny, gỡ bypass sau khi seed `com_acc_role_btn`. (3) `BTN_CODE` chỉ 6 mã, chưa có nút nghiệp vụ ACC (Thêm/Sửa/Xóa/Duyệt phiếu). (4) Thiếu test cho các guard.

---

### G1-1 Đăng nhập / đăng xuất / refresh token / quên-đặt lại mật khẩu / device trust (OTP) — Một phần
**Phạm vi code:**
- proto: `clt-com/com-proto` (auth RPC — chưa mở file)
- service: `clt-com/com-service/src/module/auths/{auth.service.ts(1640 dòng),grpc-auth.controller.ts,token-store.service.ts,password-link.service.ts,device-trust/*}`
- BFF: `clt-com/com-bff/src/presentations/auths/auths.controller.ts`; acc-bff chỉ xác thực: `clt-accounting/acc-bff/src/auth/*`
- FE: `clt-common/host-fe/src/features/{login,forgot-password,reset-password}`; `clt-accounting/acc-fe/src/{features/login,lib/auth-refresh.ts,lib/http.ts,lib/auth-tokens.ts,remote/RemoteSessionBridge.tsx}`; OTP UI: `clt-com/com-fe/src/features/login/index.tsx`
- spec: `acc-spec-kit/specs/001-accounting-sprint1-foundation/enhancement-framework/{login-logout-flow,change-reset-forgot-password}/spec.md`; `002-.../login/{validate-tenant-inactive-khi-login,validate-module-het-han-trial-khi-login}`

**1. Mục đích.** Xác thực người dùng theo (mã công ty, email/user name), cấp cặp access (RS256, 5 phút) + refresh token, giữ phiên liên tục, thu hồi phiên, và phục hồi mật khẩu.

**2. Yêu cầu.** `login-logout-flow` FR-001..007 (phiên hợp lệ bắt buộc; thông báo lỗi chung không lộ lý do — FR-003; logout kết thúc phiên ngay; hết phiên khi nhàn rỗi — FR-005; chặn tenant inactive — FR-006; phân giải tenant mỗi lần login — FR-007). `change-reset-forgot-password` FR-001..007 (đổi mật khẩu cần mật khẩu cũ; link reset hạn ngắn, dùng một lần; policy mật khẩu; vô hiệu link sau khi dùng). Spec 002: chặn login khi tenant inactive / module hết hạn trial.

**3. Luồng.** host-fe `/login`, `/forgot-password`, `/reset-password` (`features/*`); acc-fe standalone có `pages/login|forgot-password|reset-password`. `RequireAuth` chuyển về `/login` kèm đường dẫn muốn vào (`utils/loginRedirect`).

**4. Frontend.** Token lưu `localStorage` (`lib/auth-tokens.ts`), gửi `Authorization: Bearer` (`http.ts:~197`). 401 -> `refreshAccessToken({force:true})` rồi retry; 401 từ chính endpoint refresh là kết thúc (`http.ts:255-295`); 409 `SESSION_IDENTITY_MISMATCH` xử lý riêng (`:263`). `auth-refresh.ts` dùng khóa `clt-office.auth-refresh` chung với host-fe (refresh token dùng một lần, nên phải tuần tự hóa giữa tab/host/remote) + `token-refresh-scheduler` + hết hạn chia sẻ qua localStorage. `RemoteSessionBridge` đồng bộ một chiều host -> remote (profile, corpCode, prdno, theme). Lưu ý: nhiều comment trong `auth-refresh.ts` còn nói "httpOnly cookie" trong khi `auths.controller.ts` ghi rõ token chỉ trong body/Bearer (cookie đã bỏ) — comment lỗi thời.

**5. Backend.** `AuthService.login` (`auth.service.ts:478`): tra company (không có -> `rejectUnknownAccount` giả lập bcrypt chống đo thời gian) -> `TENANT_INACTIVE` -> tìm user theo `usr_eml`/`usr_nm` -> `USER_INACTIVE` -> `assertNotLocked` theo policy -> bcrypt -> đếm sai/khóa (`USER_BLOCKED`, mail `mailAccountLocked`) -> `assertEmployeeAllowsLogin` -> nếu `policy.deviceTrustEnabled` đánh giá thiết bị, chưa tin cậy -> `startDeviceOtp` (OTP email) -> `issueSession`. `refreshToken` (`:1133`): verify chữ ký, `type==='refresh'`, `consumeRefreshToken(jti)` (xoay vòng, dùng một lần; cửa sổ replay `ROTATION_REPLAY_TTL_SECONDS=30`), kiểm user còn active/không khóa từ DB, kiểm `getSessionRevocation` (đổi mật khẩu/vô hiệu hóa), cấp cặp mới. Reset: `resetPassword` peek token, kiểm policy (8–30 ký tự, chữ+số+ký tự đặc biệt), cập nhật rồi mới consume, `clearMustChangePassword`, `revokeUserSessions`.

**6. API.** com-bff `auth/`: `POST login`, `POST verify-device-otp`, `POST resend-device-otp`, `GET company-code`, `POST refresh-token`, `POST logout` (không @Public), `POST forgot-password`, `GET verify-reset-token`, `POST reset-password` (`auths.controller.ts:93-192`) -> các RPC tương ứng trong `grpc-auth.controller.ts`. acc-bff KHÔNG có controller auth; chỉ verify access token bằng `JWT_PUBLIC_KEY` (không có key thì dừng khi khởi động).

**7. Bảng DB.** `public.com_auth_tkn` (tkn_tp REFRESH/REFRESH_USED/BLACKLIST/RESET_PWD…, `tkn_key`, `val_dat`, `exp_dt`; `token-store.service.ts:6`); bảng user theo schema tenant (`usr_eml`, `usr_nm`, `usr_pwd`, `usr_sts`); company (`useFlg`); bảng device/security event (suy từ `device-trust/*` — [Giả định] tên bảng chưa mở).

**8. Phân quyền.** `/login`, `/refresh-token`, `/forgot-password`... `@Public()`; còn lại qua `AuthGuard` (com-bff) / `RestAuthGuard` (acc-bff). Access token có `type:'access'` để tách khỏi refresh token cùng khóa ký (`jwt-auth.service.ts`).

**9. Quyết định kỹ thuật.** Chống liệt kê tài khoản (cùng lỗi/timing); refresh xoay vòng + blacklist access jti; device token qua header `X-Device-Token`, không cookie; `DEACTIVATION_FLAG_TTL_SECONDS=6 phút` > TTL access 5 phút (`token-store.service.ts:8`).

**10. Lỗi.** `TENANT_INACTIVE`, `USER_INACTIVE`, `USER_BLOCKED`, `INVALID_CREDENTIALS`, `PASSWORD_POLICY`; OTP sai/hết hạn trả HTTP 200 `success:false` + `type`; refresh lỗi -> `invalidRefreshToken()`.

**11. Test.** com-service `test/auth.service.spec.ts` (42 `it`), `device-trust.spec.ts` (21), `token-store.service.spec.ts` (25), `auth.controller.spec.ts` (7); com-bff `auths.controller.spec.ts` (14), `auths.service.spec.ts` (7); acc-bff `jwt-auth.service.spec.ts`, `session-identity.spec.ts`; acc-fe `lib/__tests__/authRefreshRules.test.ts`. Chưa thấy test cho host-fe login/forgot/reset (chưa kiểm tra đủ).

**12. Thách thức/đề xuất.** (1) UI nhập OTP device trust chỉ có ở `clt-com/com-fe/src/features/login`; host-fe và acc-fe login không có tham chiếu `otpSessionId`/`hwidHash` — nếu bật `SEC_DEVICE_TRUST_ENABLED` (mặc định `deviceTrustEnabled:false`, `security-policy.service.ts:30`) cho tenant thì đăng nhập qua host-fe/acc-fe [Giả định] không hoàn tất được. (2) FR-005 (hết phiên do nhàn rỗi) chưa tìm thấy cơ chế riêng — chỉ có TTL refresh; chưa xác minh. (3) Dọn comment cookie lỗi thời. (4) Tách `auth.service.ts` 1640 dòng.

---

### G1-2 Tạo tenant / công ty và provisioning schema kế toán — Một phần
**Phạm vi code:**
- proto: `clt-com/com-proto` (CompanyService), `clt-accounting/acc-proto/src/app/acc/company/` (đường dẫn chưa liệt kê lại)
- service (COM): `clt-com/com-service/src/module/{companies/company.service.ts,companies/accounting-init.ts,companies/tenant-limit.service.ts,company-codes,common-outbox,kafka}`
- service (ACC): `clt-accounting/acc-service/src/infrastructure/kafka/{kafka.service.ts,kafka-dynamic-consumer.service.ts,acc-tenant-provision.service.ts}`, `src/domains/company/{company.service.ts,company-defaults.util.ts,company-provision.constants.ts,company-purge.constants.ts}`, `scripts/saas_template_acc.sql`
- BFF: `clt-com/com-bff/src/presentations/companies/companies.controller.ts`; acc-bff controller công ty/data set — chưa xác định được đường dẫn (lệnh grep bị timeout)
- FE: `clt-accounting/acc-fe/src/features/accounting/company/{index.tsx,FiscalYearModal.tsx,DetailPanel.tsx,fiscalYears.ts}`; `components/layout/RequireCompanyManagementAccess.tsx` (đã @deprecated, thay bằng `RequireMenuAccess`)
- spec: `acc-spec-kit/specs/002-accounting-sprint2-tenant-admin/{company-management,tenants-management/quan-ly-tenants,tao-du-lieu-ke-toan-cong-ty/spec.md}` (chưa đọc FR — hạn chế ngân sách)

**1. Mục đích.** Hai cấp khác nhau cần phân biệt: (a) TENANT = công ty khách hàng trong COM (`public.com_co`, schema `acc_<coCd>`); (b) "company/data set" kế toán = `corpCode` + năm tài chính (`prdno`) bên trong schema tenant. Khi CLT cấp module ACC cho tenant thì phải tạo schema kế toán rỗng + data set mặc định.

**2. Yêu cầu.** Spec 002 (`tao-du-lieu-ke-toan-cong-ty` FR-006g: Owner User của tenant sở hữu data set và vào nhóm Admin nội bộ kế toán — trích từ comment code `acc-tenant-provision.service.ts`). Các FR khác chưa đọc. Quy tắc suy ra từ code: loại kế toán `acctTypeCd` ∈ {200,133,99} (`accounting-init.ts` `TENANT_ACCT_TYPE_CODES`), `stDt/endDt` 8 chữ số.

**3. Luồng.** Platform operator cấp module ACC (kèm `accounting` init: acctTypeCd, stDt, endDt, prdno) -> COM lưu -> sự kiện -> ACC tạo schema -> người dùng tenant vào acc-fe thấy data set mặc định; màn `features/accounting/company` quản lý data set và năm tài chính.

**4. Frontend.** `features/accounting/company` (danh sách, `DetailPanel`, `FiscalYearModal`, `useAcctTypeOptions`). Không đọc chi tiết.

**5. Backend.** Chuỗi phát: `company.service.ts` gọi `emitTenantModuleGranted` (`:1085,1112,1239`; định nghĩa `:1250`) ghi sự kiện `tenant.module_granted` (payload `coCd,coNm,coDmn,taxCd,coAddr,action:INIT_TENANT_DB,modules,activatedModules,accounting`) vào outbox `ComOutboxService.insertEvent` cùng giao dịch; `com-outbox-publisher.job.ts` publish lên Kafka (cron mỗi 10 giây + đẩy ngay sau commit; `:126`). Đổi tên/MST/địa chỉ phát `tenant.profile_updated` (`:1303`, `strict:true`). Phía ACC: `kafka-dynamic-consumer.service.ts` subscribe regex `^<KAFKA_TOPIC_PREFIX>\..+` (mặc định `clv.local`, `fromBeginning:true`) -> `kafka.service.ts:~55-80` định tuyến: `srcMdlCd==COM` + `TENANT_MODULE_GRANTED_EVENT` -> `AccTenantProvisionService.provision`; `TENANT_PROFILE_UPDATED_EVENT` -> `syncProfile`. `provision` hai pha: (1) `createTenantSchema`: giao dịch bằng admin client, kiểm idempotency `public.consumed_events`, `CREATE SCHEMA` + `CREATE TABLE ... (LIKE <template> INCLUDING ALL)` cho mọi bảng template, cài trigger `AC_EXCH_MNGSUM_T`, chép dữ liệu `AC_SYS_VOUCHER_CATEGORY`; (2) `seedDefaultDataSet`: trong `UserContextStorage` với `usrId = <coCd>_admin`, nếu chưa có data set/năm tài chính thì `companyService.createCompany` (corpCode/corpNm/prdno/stDt/endDt/acctTypeCd từ `tenantAccountingDefaults`), `writeProfile`, ghi `consumed_events`, commit.

**6. API.** com-bff `companies`: `GET /`, `GET current`, `GET profile`, `GET :coCd`, `POST /`, `PUT /`, `PUT profile` (`companies.controller.ts:47-120`) -> RPC `createCompany/updateCompany/getCompanyDetail/getCurrentCompany/getCompanyProfile/getCompanyList` (`grpc-company.controller.ts`). ACC: RPC `CompanyService` `GetListCompany, GetSelectableCompanies, VerifyCompanyAccess, GetCompany, CheckCorpCode, CreateCompany, UpdateCompany, CheckDeleteCompany, DeleteCompany, HasFiscalYear, GetListFiscalYear, ValidateFiscalYear, SaveFiscalYear, DeleteFiscalYear` (`company.controller.ts:34-111`). Event: Kafka `tenant.module_granted`, `tenant.profile_updated` (không phải REST/gRPC).

**7. Bảng DB.** COM: `public.com_co`, `public.com_acc_mnu` (module cấp), `public.com_outbox` — [Giả định] tên bảng outbox, chưa mở `com-outbox.service.ts`. ACC: `public.consumed_events(event_id, co_cd, event_type)`; schema `acc_<coCd>` nhân bản từ template (`TEMPLATE_SCHEMA`; DDL `scripts/saas_template_acc.sql`, `create-consumed-events.sql`, `saas_template_acc_data.sql`); purge xóa theo `company-purge.constants.ts`; giới hạn user/role `tenant-limit.service.ts` (`assertCanCreateUser/Role`).

**8. Phân quyền.** Cấp module/tenant: `PlatformOperatorGuard` (chỉ `SUPER_ADMIN`) cho nhóm menu/module (xem G1-3); consumer ACC chạy không qua JWT (sự kiện nội bộ), actor giả lập `<coCd>_admin`.

**9. Quyết định kỹ thuật.** Transactional outbox + publisher cron (an toàn khi Kafka lỗi); consumer idempotent bằng `consumed_events`; schema-per-tenant clone bằng `LIKE INCLUDING ALL` (không sao chép trigger/dữ liệu -> bù thủ công cho trigger và `AC_SYS_VOUCHER_CATEGORY`, `provision.service:~75-85`); seed chỉ khi chưa có dữ liệu ("seed_skipped_exists").

**10. Lỗi/edge.** Trùng event -> bỏ qua, log `acc.tenant_provision_skipped_duplicate`; lỗi pha 1 rollback rồi ném lại; `handleProcessingFailure` (`kafka.service.ts:122`) cho thử lại tối đa `MAX_ATTEMPTS` rồi BỎ QUA message (không DLQ) — mất provisioning nếu lỗi kéo dài. Bộ đếm `attempts` nằm trong bộ nhớ.

**11. Test.** `acc-tenant-provision.service.spec.ts` (chỉ 1 `it`), `company-defaults.util.spec.ts`, `company-provision.constants.spec.ts`/`company.controller.spec.ts` (mỗi file 12 dòng, gần như placeholder), com-service `accounting-init.spec.ts` (4), `com-outbox.service.spec.ts` (4), `com-outbox-publisher.job.spec.ts` (8), `companies/test/company*.spec.ts` (4 file). Không có test cho `kafka.service.ts` routing hay `createTenantSchema` thật trên DB. acc-fe `features/accounting/company`: chưa kiểm test.

**12. Thách thức/đề xuất.** (1) Bỏ message sau MAX_ATTEMPTS mà không DLQ/cảnh báo -> tenant có module ACC nhưng không có schema; cần DLQ hoặc job đối soát `public.com_acc_mnu` với schema thực. (2) `LIKE INCLUDING ALL` bỏ sót trigger/dữ liệu template -> dễ lệch khi thêm trigger mới. (3) Test provisioning rất mỏng (1 `it`). (4) Cần đọc FR spec `tao-du-lieu-ke-toan-cong-ty` để so khớp (chưa làm).

---

### G1-4 Chọn công ty & năm tài chính, ngữ cảnh request — Một phần (chưa đọc hết)
**Trạng thái:** Một phần — luồng header đã xác minh; validation allow-list phía acc-service và `utils/legacy-tenant.util.ts` chưa mở.
**Mục đích.** Tenant cố định theo JWT (`usrCoCd` -> schema `acc_<coCd>`); người dùng chọn thêm data set (`corpCode`) và năm tài chính (`prdno` = `AC_PRDNO_T.PRDNO`) để mọi RPC chạy đúng phạm vi.
**Luồng/Code chính.**
- acc-fe `lib/http.ts:197-231`: gắn `Accept-Language`, `Authorization`, `x-menu-url`; từ `useCompanyStore.selected` gắn `x-corp-code`; `x-prdno` lấy theo `useFiscalYearStore.byCorpCode[corpCode]` (không gửi năm của data set khác). `x-memb-busnpers-no` CỐ Ý KHÔNG gửi (acc-service bỏ qua — comment `http.ts:218-222`).
- acc-bff `infrastructure/interceptors/rest-context.interceptor.ts:17-53`: lấy `accept-language`, `x-corp-code`, `x-memb-busnpers-no`, `x-prdno`, IP (`x-forwarded-for` -> `req.ip` -> socket) vào `requestContext` (AsyncLocalStorage); `auto-metadata-grpc-client.factory.ts:~47` đặt lại thành gRPC metadata.
- acc-service `infrastructure/interceptors/user-context.interceptor.ts:56-110`: ném `BadRequestException('Missing tenant id')` nếu thiếu tenant; ánh xạ ngôn ngữ ko->KOR, vi->VIE, còn lại ENG (`toLegacyLangCd`); đọc `x-corp-code`, `x-prdno`, `x-client-ip`; `resolveLegacyCorp(tenantCoCd)` suy `membBusnpersNo` + schema.
- Nguồn danh sách công ty: `hooks/useMyCompanies.ts`, `config/accCompanies.ts`; ở chế độ MF host truyền `corpCode`/`prdno` qua `RemoteSessionBridge` (xem G1-1).
**Bảng DB.** `SH_CORP_T` (PRDNO mặc định khi thiếu header — theo comment `http.ts:222`), `AC_PRDNO_T`.
**Test.** Không tìm thấy test riêng cho interceptor (chưa kiểm hết).
**Lưu ý.** `x-corp-code` chỉ là gợi ý từ client; tính hợp lệ do allow-list trong acc-service (`domains/company/company.service.ts:222` `verifyCompanyAccess`) — chưa xác minh interceptor gọi nó cho mọi RPC hay chỉ một số. Đa tab: một cặp token dùng chung -> có chốt `SESSION_IDENTITY_MISMATCH` (409).

---

### G1-5 Thông báo (inbox SSE, email, web push, template, preference) — Một phần (xác minh sơ bộ)
**Trạng thái:** Một phần / chưa xác minh sâu — xác nhận cấu trúc các tầng; chưa đọc nội dung worker nên không khẳng định "Hoàn chỉnh".
**Mục đích.** Dịch vụ thông báo đa kênh (in-app, email, browser push) với template, preference theo kênh, delivery batch/retry.
**Luồng/Code chính.**
- ntfc-service: `clt-ntfc/ntfc-service/src/{modules/{admin,api,delivery,self,shared},workers/{fanout,delivery-dispatch,delivery-in-app,delivery-email,delivery-browser-push},kafka}`; hàng đợi pg-boss `workers/pg-boss-queue.ts`; web push `modules/delivery/providers/web-push`.
- com-bff proxy: `presentations/notification-{inbox,template,type,delivery,channel-*,smtp-config,browser-push,profile,user-*}`; inbox SSE: `notification-inbox/*.controller.ts:54` `@Sse('stream')`.
- UI: host-fe `features/notification-inbox`; acc-fe `features/admin/{notification-inbox,notification-channel-setting}` (`InboxList.tsx`, `useInboxFeed.ts`, `ChannelsSection.tsx`) + `components/layout/NotificationBell.tsx`.
- Deferred đã xác minh: `com-bff/src/common/config/permission-map.ts:~156` ghi rõ quyền nút (button-level) cho quản trị thông báo "chưa seed" nên các mutation cố ý vắng khỏi `PermissionMap`.
- Spec: `acc-spec-kit/specs/001-accounting-sprint1-foundation/enhancement-framework/{email-notification-service,enhance-notification-service,system-noti}` (chưa đọc FR).
**Bảng DB.** Trong `ntfc-service/src/entities` — chưa liệt kê.
**Test.** Có `pg-boss-queue.spec.ts`, `web-push-subscription.spec.ts`; còn lại chưa đếm.
**Lưu ý.** acc-fe chỉ có 2 thư mục notification (inbox, channel-setting); các màn admin template/type/delivery/SMTP có vẻ nằm ở com-fe [Giả định, chưa kiểm com-fe].

---

### G1-6 Quản trị user/nhân viên/org, audit log, tỷ giá, HRM sync, file storage, language — Một phần (xác minh sơ bộ)
**Trạng thái:** Một phần / chưa xác minh sâu — xác nhận vị trí và sự tồn tại; không đọc logic chi tiết.
**Mục đích.** Quản trị tenant: user/employee/org/role, nhật ký thao tác, tỷ giá, đồng bộ nhân sự HRM, lưu file, đa ngôn ngữ.
**Code chính.** com-service `src/module/`:
- `admin-users` (các RPC bọc `assertAnyMenuAccess`, xem G1-3), `employees`, `organizations`, `roles`.
- `audit-log` (`audit-log.writer.ts`, `audit-log-purge.job.ts` cron 3h sáng).
- `currencies/exchange-rate-sync.job.ts:54` `@Cron(EVERY_MINUTE)` (đồng bộ tỷ giá; bảng từ migration `CreateComExchRateTable`). Nguồn Vietcombank: không xác nhận được trong job — Chưa xác minh.
- `hrm-employee-sync/hrm-employee.consumer.ts` và `hrm-batch-sync/hrm-batch.consumer.ts` (Kafka); `batch-jobs/com-batch-runner.ts:116` cron mỗi phút.
- `files/file-storage.client.ts` + `grpc-file.controller.ts`; `language-management` (service + gRPC).
- acc-fe: `features/admin/employee-management` (lần liệt kê chỉ thấy `AdministrativeSelect.tsx` — chưa xác nhận đủ); `services/api/admin/{users,employees,roles}.ts` gửi `x-button-code` (G1-3).
**Bảng DB.** `com_exch_rate` (suy từ tên migration), bảng audit (chưa mở `audit-log.repository.ts`), `com_usr_role`, `com_acc_role`.
**Test.** Có: `hrm-employee-sync.service.spec.ts`, `audit-log/test/audit-log-options.service.spec.ts`, thư mục `test` ở `files`, `batch-jobs`, `hrm-batch-sync`. Không thấy cho `language-management`.
**Lưu ý.** Spec liên quan: `002-.../company-management/{quan-ly-users,quan-ly-employees,quan-ly-roles}` và `tenants-management/audit-log` (chưa đọc FR). Nên đọc tiếp: `exchange-rate-sync.job.ts`, `hrm-employee-sync.service.ts`, `audit-log.writer.ts`, `file-storage.client.ts`.

---

### Chưa rõ / không xác minh được trong nhóm này
- Không đọc FR của spec RBAC, tenants-management, tao-du-lieu-ke-toan-cong-ty, audit-log, employees (hết ngân sách).
- acc-bff controller công ty/data set: lệnh grep bị timeout; đường dẫn chưa xác định.
- `assertAnyMenuAccess` chỉ thấy ở `admin-users`; chưa dò hết RPC com-service khác có tự kiểm quyền hay không.
- `UserContextInterceptor` có validate `x-corp-code` với allow-list cho mọi RPC hay không.
- Tỷ giá Vietcombank (nguồn, lịch) và đồng bộ HRM: chỉ xác nhận file/cron.
- Cơ chế hết phiên do nhàn rỗi (FR-005 login-logout): chưa tìm thấy.
- `GrpcJwtGuard` trong acc-service: chỉ dựa vào comment ở `user-context.interceptor.ts`, chưa mở guard.

### Bảng tổng hợp nhóm (cuối)
| ID | Tính năng | Trạng thái | Ghi chú |
|----|-----------|-----------|---------|
| G1-3 | RBAC menu/role/button | Một phần | Quyền menu/nút chỉ ở com-bff + FE; acc-bff chỉ xác thực JWT, acc-service không kiểm quyền -> khoảng trống |
| G1-1 | Đăng nhập/refresh/reset/device trust | Một phần | Backend đầy đủ + test dày; UI OTP device trust chỉ ở com-fe, không có trong host-fe/acc-fe |
| G1-2 | Tạo tenant & provisioning ACC | Một phần | Outbox -> Kafka -> clone schema; bỏ message sau MAX_ATTEMPTS không DLQ, test mỏng (1 it) |
| G1-4 | Ngữ cảnh request (corp/prdno/lang) | Một phần | Header FE->BFF->service xác minh; allow-list chưa mở |
| G1-5 | Thông báo | Một phần (sơ bộ) | Cấu trúc đủ kênh; quyền nút deferred; chưa đọc worker |
| G1-6 | User/audit/tỷ giá/HRM/file/lang | Một phần (sơ bộ) | Đã định vị code; chưa đọc logic |

---

## 4. Lõi chứng từ và nghiệp vụ cuối kỳ

(Đường dẫn gốc: `clt-accounting/` = d:/HoangHao/CLV/CLT_Office/clt-accounting. Viết tắt: `SC` = `acc-service/src/domains/slip-common`.)

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|----|-----------|-----------|----------------|
| G2-1 | Vòng đời chứng từ dùng chung | Một phần | Hợp đồng list/save/delete(preview+force) dùng chung; adjacent/has-data-after KHÔNG dùng chung; sales-slip save không gọi guard khóa sổ |
| G2-2 | Dựng bút toán AC_GNR_SLIP_T | Một phần | 1 dòng grid -> 2 dòng sổ (DEB_CRD 3/4) rõ ràng; làm tròn bằng số JS (float) |
| G2-3 | Đánh số chứng từ | Một phần | resolveVoucherNo (FOR UPDATE, độ dài 20/50) và renumber transactional khá chắc; voucher-renumber.service không có spec; FE chưa đọc |
| G2-4 | Khóa sổ và kỳ kế toán | Một phần | Cơ chế khóa có log và khóa lạc quan; nghi lỗ hổng: sales-slip save, tool-acquisition không gọi guard; assertInOpenPeriod ít dùng |
| G2-6 | Đánh giá lại ngoại tệ | Một phần | TODO(NC-2): guard đã kê khai thuế khi xóa chưa làm; spec còn Draft |
| G2-7 | Kết chuyển lãi lỗ | Chưa xác minh | Đủ tầng, 14 test, không có spec.md (chỉ legacy analysis); chưa đọc engine/writeSlip |
| G2-5 | Chứng từ khác | Chưa xác minh | Đủ tầng + guard khóa sổ/kỳ; chưa mở FE/spec |
| G2-8 | Kết chuyển số dư cuối năm / cash-out-exchange-rate / fx-period-guard | Một phần | closing-carryforward nằm trong opening-balance, TT88 UNIMPLEMENTED, không có spec.md; cash-out/fx guard có test |

---

### G2-1 Vòng đời chứng từ dùng chung — Một phần
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/slip_common/base/v1/slip_common.proto` (`SearchSlipRequest`:214, `SlipListResponse`:251, `SaveSlipResponse`:264, `DeleteSlipsRequest`:274, `DeleteSlipsResponse`:289, `SlipDeleteNote`:305, `SlipDeleteImpact`:312, `SlipWarning`:395)
- service: `SC/slip-list.ts`, `SC/slip-delete-preview.ts`, `SC/related-slips.ts`, `SC/purcsale-delete-guard.service.ts`, `SC/slip-support.ts` (`rejectSlip` = `createReject('SLIP')`:155); ví dụ `acc-service/src/domains/sales-slip/sales-slip.service.ts`
- BFF: `acc-bff/src/presentations/sales-slip/sales-slip.controller.ts` (`@Controller('accounting/sales-slips')`)
- FE: `acc-fe/src/features/accounting/slip-common/{SlipListView,useSlipListDelete,useSlipListDeleteReview,useDeleteCheckFlow,slipDeleteCheck,blockedDeleteCheck}`
- spec: không có spec tổng cho lõi (proto comment trích legacy ACPU10100000/ACSA10100000) — phần spec Chưa xác minh

1. **Mục đích:** một hợp đồng chung cho các màn chứng từ (P30/P50/P60/S30/S40, cash/bank): tìm kiếm phân trang, lưu (tạo/sửa), xóa nhiều dòng 2 bước (xem trước -> xác nhận), liên kết chứng từ liên quan.
2. **Yêu cầu:** nguồn là chú thích proto + mã legacy (`USP_ACPS20100000_VALIDATE_DELETE` nhắc trong `purcsale-delete-guard.service.ts`; R12 khóa sổ; MSG_6587). Không có spec tổng.
3. **Luồng:** `SlipListView` (bộ lọc ngày + từ khóa, tick dòng giữ qua trang) -> nút Xóa -> `useSlipListDelete` gọi `previewFn` (`preview:true`) -> `DeleteCheckModal` (xác nhận đơn giản nếu không dòng nào bị chặn, hoặc popup liệt kê dòng bị chặn/cảnh báo) -> xóa thật luôn kèm `force=true` (`useSlipListDelete.tsx:15-17`).
4. **FE:** `useDeleteCheckFlow.tsx` là hook generic (`preflight`/`execute`); `useServerPaging(SORTABLE_FIELDS)` cho phân trang/sort phía server (`SlipListView.tsx:92`).
5. **BE:** list: `getListSalesSlip` -> `resolvePaging(..., {sortable: SLIP_SORT_COLUMNS_SALES_SLIP})` -> `repo.findList` -> `toListItems` (`sales-slip.service.ts:224-262`). Save: `saveSalesSlip` (:552) kiểm header/ngày/BIZ_CD/chi tiết/CUST_CD -> tạo mới thì `nextSlipNo` + `buildMembSlipNo` -> validate cờ tài khoản -> `resolveVoucherNo` -> `repo.saveHeader` -> `replaceItems` -> dựng sổ. Delete: `deleteSalesSlips` (:919): gom `blocked` (khóa sổ/offset/tham chiếu) -> nếu `!force` trả `warnings` mà KHÔNG xóa; nếu `force` mới `repo.deleteSlips` + `recomputeSourceBanAmt` + `applyDaySumDecrement`.
6. **API:** `GET /accounting/sales-slips` -> `GetListSalesSlip`; `GET :membSlipNo`; `POST` / `PUT :membSlipNo` -> `SaveSalesSlip`; `DELETE` (query) -> `DeleteSalesSlips`; `GET :membSlipNo/edit-check` -> `ValidateSalesSlipEdit` (kiểm tra trước khi cho sửa).
7. **Bảng:** `AC_SLIP_H_T`/chi tiết (header/detail, tên chính xác theo repository — Chưa xác minh từng bảng), `AC_GNR_SLIP_T` (sổ), `AC_REL_SLIP_T` (liên kết; `normalizeReferences` bỏ rỗng/tự tham chiếu/trùng — `related-slips.ts`), `AC_CSBK_H_T` (cash/bank).
8. **Phân quyền:** tenant lấy từ `slip.tenant()` (UserContext); RBAC theo route Chưa xác minh.
9. **Quyết định:** (a) tách chặn cứng và cảnh báo: `PURCSALE_DELETE_BLOCK_CODES` (NOT_FOUND, BOOK_LOCKED, HAS_DEBT_OFFSET, IS_DEBT_OFFSET_TARGET, PURCHASE_SLIP_REFERENCED, _FEE_ALLOCATED, _HAS_RETURN/_DISCOUNT) vs `PURCSALE_DELETE_WARN_CODES` (FEE_DESTINATION, STOCK_ISSUED_AFTER, TAX_DECLARED) — cảnh báo cần `force=true` (`purcsale-delete-guard.service.ts:17-36`). (b) `blockingCodeOf`: khi preview không ném lỗi có cấu trúc mà báo dòng đó bị chặn với mã riêng (`slip-delete-preview.ts:34-46`). (c) `buildDeletePreview`: `deletedSlipNos` = những gì xóa thật sẽ xóa. (d) `DeleteSlipsResponse.impact` chỉ vài domain điền (cash payment FR-033).
10. **Lỗi:** `REQUIRED_FIELD`, `SLIP_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `NOT_FOUND`, `ALL_REFERENCED` (khi force mà không còn dòng nào xóa được), `BOOK_LOCKED` (MSG_6587), `INVALID_DATE`, `SLIP_DT_BEFORE_WRITE_DT`.
11. **Test:** `SC/*.spec.ts` ~330 `it(...)` tổng; lõi xóa/liên kết: `purcsale-delete-guard.service.spec.ts` 4, `related-slips.spec.ts` 5, `delete-notes.spec.ts` 2; `sales-slip.delete.spec.ts` 5. `slip-list.ts`, `slip-delete-preview.ts` không có spec riêng. Test FE cho `useSlipListDelete`: không kiểm tra [Chưa xác minh].
12. **Thách thức:** (i) Adjacent (prev/next) và has-data-after KHÔNG có hợp đồng chung: `findAdjacent` chỉ ở `purchasing-invoice.service.ts:296` (`prevMembSlipNo/nextMembSlipNo`); has-data-after nằm rải ở các domain tool-* (tool-cost-allocation, tool-adjustment, tool-disposal). (ii) Delete có 2 dạng preview: `DeleteSlipsRequest.preview` tường minh vs sales-slip dùng `force=false` làm preview (proto comment :283-286) — nên thống nhất. (iii) `deleteSalesSlips` gọi `findRawRowsBySlip` tuần tự theo từng chứng từ (N+1). (iv) Sales-slip save không gọi guard khóa sổ — xem G2-4.

---

### G2-2 Dựng bút toán AC_GNR_SLIP_T — Một phần
**Phạm vi code:**
- service: `SC/journal-lines.ts` (335 dòng), `SC/sales-journal.ts`, `SC/purchase-journal.ts`, `SC/purchasing-invoice-journal.ts`, `SC/fx-journal.ts`, `SC/slip-calc.ts`, `SC/slip-tax.ts`, `SC/debt-offset.ts`, `SC/slip-name-lookup.ts`
- proto: `JournalLine` trong `slip_common.proto:321`
- FE: `slip-common/useSlipCalc.ts`, `TaxPanel.tsx`, `PaymentPanel.tsx`
- spec: `acc/PORTING-PURCHASE-SALES-CALC.md` (nêu trong `slip-calc.ts:5`), `[AMP §1.5 R36, §4.8]`

1. **Mục đích:** biến các dòng grid chứng từ thành sổ chi tiết `AC_GNR_SLIP_T`.
2. **Yêu cầu:** R36 (AMP §1.5) và cột INSERT (AMP §4.8) port từ `ACBK10100000.cs` DETAIL_SAVE; calc từ `ACPS10100000.cs` (SetConvertDataForGrid, AfterCellUpdate) — theo comment trong code.
3. **Luồng:** màn lưu -> service resolve `NameMaps` từ catalog -> `buildJournalRows` -> (ngoại tệ) `applyFxToJournalRows` -> repository insert; xóa thì `applyDaySumDecrement`.
4. **FE:** tính phía client (`useSlipCalc`) rồi server tính/ghi lại.
5. **BE — quy tắc cốt lõi (`journal-lines.ts`):**
   - 1 dòng grid = 2 dòng sổ: `DEB_CRD='3'` (Nợ) với `DSPY_SEQ = LINE_NO||'0010'` và `DEB_CRD='4'` (Có) với `LINE_NO||'0011'` (:281-:314). `OFFSET_ACC_SBJ_CD` của dòng Nợ = TK Có và ngược lại.
   - Tên (`CUST_NM`, `EXGR_NM`, `COST_OB_NM`, `CNSTRTN_NM`) tra từ `NameMaps` qua `nameFor` — không tin tên client; ngoại lệ `DEPT_NM` fallback tên picker (khớp ghi chú dự án).
   - `buildSharedRow` làm tròn `AMT`, `ORG_CALC_AMT` bằng `roundAmount(Number(x), roundingMode)` (:190-201), mặc định mode `'2'`.
   - Làm tròn (`slip-calc.ts:103-125`): `'0'` floor, `'1'` ceil, `'2'` half-away-from-zero; `roundAmount` scale 0; làm tròn thuế theo `SY_ENV_SET_T MNGM_CODE 10630`.
   - Chuỗi tính dòng: `applyUnitConversion` -> `applyLineAmount` -> `applyDiscount` -> `applyImportTax`/`applyVat` -> `applyTotal` (`recalcLine`:390).
   - Ngoại tệ: `applyFxToJournalRows` thêm cặp chênh lệch tỷ giá khi TK Có có `EXCH_YN`, có `ACCT_CD`, `EXCH_AMT != 0`, tỷ giá sổ từ `computeBookRate` (`fx-journal.ts:71-110`).
6. **API:** không có route riêng — thư viện nội bộ.
7. **Bảng:** `AC_GNR_SLIP_T`, `AC_GNR_SLIP_T_CALCULATE_BACK`, bảng thuế của chứng từ, các bảng danh mục để tra tên.
8. Không áp dụng.
9. **Quyết định:** `CashBankSlipProfile` khai báo chính sách riêng từng màn (A04 nợ, `honorHeaderForeignAmount`) thay vì thừa kế ngầm.
10. **Lỗi:** `DUPLICATE_INVOICE`, `TAX_AMOUNT_MISMATCH` (`slip-tax.ts:20-21`).
11. **Test:** `journal-lines.spec.ts` 16, `slip-calc.spec.ts` 23, `slip-tax.spec.ts` 26, `fx-journal.spec.ts` 15, `purchase-journal.spec.ts` 12, `purchasing-invoice-journal.spec.ts` 20, `sales-journal.spec.ts` 3 (ít so với `buildSalesJournal` ~700 dòng), `debt-offset.spec.ts` 9.
12. **Đề xuất:** (i) Tính tiền dùng `Number` JS dù DB là `DECIMAL(21,6)`; `Math.round(value * 10^scale)` có sai số nhị phân — nên dùng thư viện decimal. (ii) `sales-journal.ts` ít test. (iii) Chưa đọc chi tiết `sales-journal.ts`, `purchase-journal.ts`, `debt-offset.ts`, `bandRows` (dùng ở `bank-customer-receipt.service.ts:332`, `bank-vendor-payment`, `sales-customer-receipt`) [Chưa xác minh].

---

### G2-3 Đánh số chứng từ (voucher-number, rule, renumber) — Một phần
**Phạm vi code:**
- service: `acc-service/src/domains/slip-common/voucher-number.ts` (232 dòng), `acc-service/src/domains/voucher-number-rule/` (controller/service/spec), `acc-service/src/domains/voucher-renumber/{renumber-plan.ts,voucher-category-map.ts,voucher-renumber.service.ts}`; repository `voucher-number-rule.repository.ts`, `purchase-voucher-number.repository.ts`, `sale-voucher-number.repository.ts`, `slip-block.repository.ts:64` (`AC_SLIP_SEQ_T`)
- BFF: `acc-bff/src/presentations/voucher-number-rule/` (`GET/PUT accounting/voucher-number-rules`), `acc-bff/src/presentations/voucher-renumber/` (`GET categories|rule|slips`, `POST check|apply`, prefix `accounting/voucher-renumber`)
- FE: `acc-fe/src/features/accounting/voucher-number-rule/{index.tsx,voucherNo.ts}`, `acc-fe/src/features/accounting/voucher-renumber/index.tsx` (chỉ 1 file index.tsx)
- spec: `acc-spec-kit/specs/003-sprint3/thong-tin-he-thong/{quy-tac-danh-so-chung-tu,danh-lai-so-chung-tu}/spec.md`

1. **Mục đích:** cấp số chứng từ tự động theo bộ đếm theo loại (`AC_SYS_AUTOID`), cấu hình quy tắc (Ký hiệu/giá trị/độ dài/hậu tố) và đánh lại số hàng loạt.
2. **Yêu cầu (spec renumber):** FR-001 bắt buộc chọn Loại chứng từ; FR-002 Từ ngày <= Đến ngày; FR-006 combo chỉ các loại đã có cấu hình; FR-008 số mới = Ký hiệu + số đệm 0; FR-009 tổng độ dài <= 20; FR-010 phần số 1-20; FR-013/014 kiểm trùng; FR-017 ghi đè quy tắc sau khi đánh lại; FR-018 một giao dịch; FR-019 đối chiếu số dòng; FR-020 KHÔNG kiểm khóa sổ; FR-021 không lưu lịch sử số cũ.
3. **Luồng:** Màn rule: lấy danh sách -> sửa Ký hiệu/Giá trị/Độ dài -> `PUT`. Màn renumber: chọn loại + khoảng ngày -> lấy chứng từ -> sắp thứ tự (▲/▼) -> Đánh lại (preview + `check`) -> xác nhận -> `apply`.
4. **FE:** mỗi màn một `index.tsx`; logic ghép số `voucherNo.ts`. Chi tiết grid chưa đọc [Chưa xác minh].
5. **BE:** `resolveVoucherNo` (voucher-number.ts): tự nhập -> kiểm độ dài (`maxVoucherNoLen`: mặc định 20, riêng category 104 và 109 là 50, :14-30) -> kiểm trùng (`isDuplicate` trên `AC_CSBK_H_T`) -> `lockRule` (`SELECT ... FOR UPDATE` trên `AC_SYS_AUTOID`) -> chỉ đẩy bộ đếm tiến khi số nhập parse ra lớn hơn `rule.value`. Tự sinh: khóa rule, duyệt `value+1, +2...` qua các số trùng, nếu quá `maxLen` -> `VOUCHERNO_TOO_LONG` (FAILED_PRECONDITION), rồi `setValue`. Nhánh `autoIncrement` + trùng: `incrementFromDuplicate` (legacy MSG_80038 "Có"). `previewVoucherNo` dùng `peekRule` (không khóa, không ghi) cho nút "số kế tiếp" (`sales-slip.service.ts:527-545`), còn lưu thật thì `resolveVoucherNo` thử lại. Renumber: `prepare` -> `buildRenumberPlan` sinh số từ (prefix, startValue, lengthValue, suffix) + thứ tự dòng client (không nhận số đã định dạng từ client); `applyRenumber` kiểm trùng lại TRONG giao dịch (`collectConflicts`), `repo.applyToTarget` cho từng bảng đích trong `voucher-category-map.ts` (383 dòng), đối chiếu `headerUpdated === resolved.length` nếu lệch -> `SLIP_CHANGED_CONCURRENTLY` (ABORTED, rollback), rồi `advanceRule`.
   - Sinh `SLIP_NO` / `MEMB_SLIP_NO` (khác `VOUCHERNO`): `AC_SLIP_SEQ_T` đếm theo ngày, `lpad(... ,6,'0')` (`slip-block.repository.ts:64-69`); `buildMembSlipNo(tenant, slipDt, slipNo)` ghép khóa chứng từ.
6. **API:** `GET voucher-number-rules` -> `GetListVoucherNumberRule`; `PUT` -> `UpdateVoucherNumberRules`; renumber: `GetVoucherCategories`, `GetVoucherRenumberRule`, `GetSlipsForRenumber`, `CheckRenumberConflicts`, `ApplyRenumber`.
7. **Bảng:** `AC_SYS_AUTOID` (rule), `AC_SLIP_SEQ_T`, header của từng loại chứng từ (`AC_CSBK_H_T`, ... theo `voucher-category-map.ts`).
8. **Phân quyền:** không thấy guard riêng ngoài tenant/JWT [Chưa xác minh].
9. **Quyết định:** server là nguồn sinh số duy nhất (preview và ghi không lệch); kiểm trùng lặp lại trong giao dịch (comment nói rõ legacy có cửa sổ race); lọc regime chỉ áp cho danh sách category, không chặn renumber chứng từ cũ (comment ở `requireConfig`).
10. **Lỗi:** `VOUCHERNO_TOO_LONG`, `VOUCHERNO_DUPLICATE` (ALREADY_EXISTS), `VOUCHER_RULE_MISSING`, `PREFIX_DUPLICATED`, `PREFIX_REQUIRED`, `LENGTH_VALUE_OUT_OF_RANGE`, `CATEGORY_NOT_ALLOWED`, `DUPLICATE_AUTO_ID`, `CATEGORY_NOT_SUPPORTED`, `DUPLICATE_VOUCHERNO`, `SLIP_CHANGED_CONCURRENTLY`.
11. **Test:** `voucher-number.spec.ts` 24, `voucher-number-length.spec.ts` 6, `voucher-number-rule.service.spec.ts` (160 dòng), `renumber-plan.spec.ts` (210 dòng), `voucher-category-map.spec.ts` (113 dòng); `voucher-renumber.service.ts` (369 dòng) không có spec riêng; FE chưa kiểm.
12. **Đề xuất:** (i) Bộ đếm khóa theo `FOR UPDATE` trên một dòng/loại -> nối tiếp hóa mọi lần lưu cùng loại (chấp nhận được, nhưng nên ghi nhận). (ii) Vòng `while (isDuplicate)` truy vấn từng số một — có thể chậm khi nhiều số trùng. (iii) Renumber không kiểm khóa sổ theo spec FR-020 -> chủ ý nhưng là rủi ro nghiệp vụ (đổi số chứng từ kỳ đã khóa). (iv) `voucher-renumber.service.ts` thiếu spec.

---

### G2-4 Khóa sổ & kỳ kế toán — Một phần (cơ chế hoàn chỉnh, độ phủ chưa đều)
**Phạm vi code:**
- service: `acc-service/src/domains/book-lock/{book-lock.service.ts,book-lock.rules.ts}`, `acc-service/src/domains/slip-common/{book-lock.ts,book-lock-rule.ts,fx-period-guard.ts}`, repository `book-lock.repository.ts`; migration `acc-service/src/infrastructure/postgresql/migrations/1791000000000-BookLockLog.ts`
- BFF: `acc-bff/src/presentations/book-lock/` (`@Controller('accounting/book-lock')`); header `x-prdno` gắn ở `acc-bff/src/infrastructure/interceptors/rest-context.interceptor.ts:30` và `auto-metadata-grpc-client.factory.ts:55`
- FE: `acc-fe/src/features/accounting/book-lock/{index.tsx,BookLockWorkspace.tsx,bookLock.rules.ts,__tests__/bookLock.rules.test.ts}`
- spec: `acc-spec-kit/specs/006-sprint6/tong-hop/khoa-so-ky-ke-toan/spec.md` (FR-008..017, FR-020..025, FR-028/029; NC-1/2/3/4/6)

1. **Mục đích:** chặn thêm/sửa/xóa chứng từ có ngày <= ngày khóa sổ (theo công ty hoặc chi nhánh) và chặn ghi ngoài kỳ kế toán mở.
2. **Yêu cầu (spec):** ngày bắt buộc (MSG_10133), ngày hợp lệ (FR-008), NC-2 ngày khóa không sau hôm nay, NC-1 hộp xác nhận khi mở khóa lùi/tắt khóa (mã `UNLOCK_CONFIRM_REQUIRED`), nhật ký thay đổi, tranh chấp đồng thời (`CONFIG_CHANGED`).
3. **Luồng:** màn Khóa sổ: xem (Sửa/Tải lại) -> Sửa (checkbox sử dụng, kiểu công ty/chi nhánh, ngày) -> Lưu -> hộp xác nhận nếu mở khóa -> nhật ký.
4. **FE:** `BookLockWorkspace.tsx` + `bookLock.rules.ts` (1 file test).
5. **BE:** `saveBookLock` (`book-lock.service.ts:74`): kiểm `LOG_TABLE_MISSING` -> khóa header `SELECT ... FOR UPDATE` (`findConfig(tenant,true)`) -> so `expectedModifyDt` (khóa lạc quan, `CONFIG_CHANGED` ABORTED) -> `validateSave` (`LOCKED_DT_IN_FUTURE`, `BRANCH_MODE_NOT_ALLOWED`...) -> không đổi thì thoát sớm -> `unlockRanges` cần `confirmUnlock` -> ghi header/chi tiết + `insertLog` trong cùng giao dịch. Quy tắc khóa dùng chung `isLockedByState` (`book-lock-rule.ts`): khóa công ty phủ mọi chứng từ; khóa chi nhánh chỉ phủ chi nhánh đó; khóa khi `dt <= cut-off`. `assertNotLocked` -> `BOOK_LOCKED` (MSG_6587); `assertInOpenPeriod(prdno, writeDt)` đọc `AC_PRDNO_T` (`ST_DT/END_DT`) theo `x-prdno` -> `REQUIRED_FIELD PRDNO` / `FISCAL_YEAR_NOT_FOUND` / `SLIP_DT_OUT_OF_PERIOD`.
6. **API:** `accounting/book-lock` GET/POST -> `GetBookLock` / `SaveBookLock`.
7. **Bảng:** `AC_BOOK_LOCKED_H_T`, `AC_BOOK_LOCKED_D_T` (join `AC_ORGZT_T`), `AC_BOOK_LOCKED_LOG_T`, `AC_PRDNO_T`.
8. **Phân quyền:** RBAC riêng cho màn khóa sổ [Chưa xác minh]; tên người sửa lấy qua com-service (`comAdminUserClient.namesByIds`, lỗi thì dùng id thô).
9. **Quyết định:** guard là hàm tự do nhận interface `IBookLockSource` để test bằng fake; mỗi domain tự gọi (không có interceptor trung tâm).
10. **Lỗi:** `BOOK_LOCKED`, `SLIP_DT_OUT_OF_PERIOD`, `FISCAL_YEAR_NOT_FOUND`, `CONFIG_CHANGED`, `UNLOCK_CONFIRM_REQUIRED`, `LOG_TABLE_MISSING`.
11. **Test:** `book-lock.rules.spec.ts` (232 dòng), `book-lock.service.spec.ts` (406 dòng), `slip-common/book-lock.spec.ts` 8, `book-lock-rule.spec.ts` 6, FE `bookLock.rules.test.ts`. Không có test kiểm độ phủ guard theo từng loại chứng từ.
12. **Độ phủ guard (đối chiếu grep `isLocked(` / `assertNotLocked(` / `isBooksLocked(`):**
   - CÓ guard: bank-receipt/payment/customer-receipt/vendor-payment, cash-receipt/payment, sales-customer-receipt, other-slip (+import), profit-loss-carryover, fx-revaluation, fixed-asset-{depreciation,disposal,revaluation,acquisition}, construction-cost-transfer, term-deposit-settlement, tool-{adjustment,cost-allocation,transfer}, purchasing-invoice (`:434` R12; xóa dùng `isBooksLockedBulk`), service-purchase (`:246`), purchase-slip (guard xóa `:1937`), cash-out-exchange-rate.
   - **Nghi lỗ hổng 1 (sales-slip):** `saveSalesSlip` (`sales-slip.service.ts:552-919`) KHÔNG gọi `assertNotLocked`; `bookLockRepo.isLocked` chỉ có ở `validateSalesSlipEdit` (:422, preflight `GET :membSlipNo/edit-check` do FE gọi) và `findSalesSlipBlockers` (:1049, xóa). Gọi thẳng `POST/PUT /accounting/sales-slips` có thể lưu vào kỳ đã khóa. [Suy ra từ code; `sales-slip.repository.ts` không có tham chiếu khóa sổ ngoài cờ e-invoice; chưa mở repository `saveHeader` để chắc chắn.]
   - **Nghi lỗ hổng 2 (tool-acquisition):** domain `tool-acquisition` không có tham chiếu BookLock/isLocked; các domain tool-* khác đều có. [Chưa xác minh đường ghi.]
   - Domain ghi sổ mà grep không thấy lock: `prepaid-expense` / `prepaid-expense-allocation` [Chưa xác minh], `opening-balance` (có thể chủ ý), `voucher-renumber` (chủ ý theo FR-020 spec đánh lại số).
   - `assertInOpenPeriod` (kiểm theo `x-prdno`) chỉ thấy dùng trong `other-slip`, `profit-loss-carryover`; phần lớn màn khác chỉ kiểm khóa sổ -> có thể ghi ngày ngoài năm tài chính đang chọn.
   - Đề xuất: guard rải rác trong ~40 điểm, dễ sót khi thêm loại chứng từ mới; nên gom vào một bước chung của luồng lưu/xóa hoặc thêm test "mọi domain ghi sổ đều gọi guard".

---

### G2-6 Đánh giá lại ngoại tệ (fx-revaluation) — Một phần
**Phạm vi code:**
- proto: service `FxRevaluationService` (LoadContext, Revaluate, BuildVoucher, SaveVoucher, GetVoucher, SearchVouchers, DeleteVoucher) — `acc-service/src/domains/fx-revaluation/fx-revaluation.controller.ts:24-48` (file .proto không mở)
- service: `fx-revaluation.service.ts` (1258 dòng), `fx-revaluation-engine.ts`, `fx-revaluation-voucher-rule.source.ts`; repository `fx-revaluation.repository.ts`
- BFF: `acc-bff/src/presentations/fx-revaluation/` (`accounting/fx-revaluation`: `GET context`, `POST revaluate`, `POST build`, `POST save`, `GET vouchers`, `GET vouchers/:membSlipNo`, `DELETE vouchers/:membSlipNo`)
- FE: `acc-fe/src/features/accounting/fx-revaluation/{index,EvaluateModal,VoucherWorkspace,SearchVoucherModal,store,saveIssues}`
- spec: `acc-spec-kit/specs/006-sprint6/tong-hop/danh-gia-lai-ngoai-te/spec.md` (Status: Draft, chờ chốt NC-1..NC-5, NC-10; cập nhật 2026-11-02 liên kết spec 007 kiểm soát chứng từ thu chi ngoại tệ sau đóng kỳ)

1. **Mục đích:** cuối tháng đánh giá lại số dư ngoại tệ của TK tiền/phải thu/phải trả theo tỷ giá cuối kỳ, lập chứng từ chênh lệch tỷ giá (nhóm E30; lãi 515/4131, lỗ 635).
2. **Yêu cầu:** MSG_6485/6486 (chọn/nhập tỷ giá; TT200 có tỷ giá mua + bán), COMM_002 không dữ liệu (FR-010), MSG_6496 chưa tick TK, MSG_10113 đã có chứng từ kỳ này, MSG_10516 kỳ sau đã có chứng từ (FR-015/016); số dư ngược chiều không được đánh giá.
3. **Luồng:** Đánh giá (EvaluateModal) -> lưới TK/chi tiết (sửa tỷ giá dòng, tính lại ngay) -> tick TK -> Lập CT -> VoucherWorkspace -> Lưu; tìm/xóa chứng từ.
4. **FE:** store riêng + `saveIssues.ts`; có `__tests__` (chưa đọc).
5. **BE:** `revaluate` (:214) -> `requirePeriod` (`YYYYMM_INVALID`/`FISCAL_YEAR_NOT_FOUND`) -> `requireRates` theo `acctTypeCd` -> chặn `ALREADY_ISSUED` (comment "NC-2 (fixes D1): never wipe results that already back a voucher" :226) -> `balances` -> `classifyAccount` (G1..G4) + `buildResults` -> `NO_DATA`. `buildVoucher` (:292) `NOTHING_TICKED`/`ACCOUNT_REQUIRED`; `assertCanIssue` (:414) `BOOK_LOCKED` (kiểm cuối tháng), `ALREADY_ISSUED`, `LATER_PERIOD_ISSUED`. `saveVoucher` (:485) kiểm lại `BOOK_LOCKED` (:505). Xóa: `assertDeletable` (:1064: `IS_DEBT_OFFSET_TARGET`, `BOOK_LOCKED`), `assertCanDelete` (:1138: `LATER_PERIOD_REVALUATION_EXISTS`, `PL_CARRIED_OVER` khi kỳ đã kết chuyển lãi lỗ).
   - **TODO(NC-2)** tại `fx-revaluation.service.ts:1181`: "FR-011 'đã kê khai thuế' guard goes here once BA confirms its data source" -> chưa có chặn xóa khi đã kê khai thuế. Nhãn "NC-2" trong TODO (kê khai thuế) khác nghĩa với "NC-2" ở comment :226 và spec (chặn đánh giá lại) — dễ nhầm.
6. **API:** như trên (REST -> RPC cùng tên).
7. **Bảng:** `AC_EXCH_RATE_T`, `AC_EXCH_VALUE_T`, `AC_EXCH_INFO_T`, `AC_EXCH_SBJ_T`, `AC_EXCH_INIT_CROV_T`, `AC_EXCH_CUST_INIT_CROV_T`, `AC_ACC_SBJ_T`, `AC_BANH_T`, `SH_BANK_ACCT_T`, `SH_CUST_T`, `SY_USE_EXCH_T`, `AC_PRDNO_T`, `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_REL_SLIP_T`.
8. **Phân quyền:** [Chưa xác minh].
9. **Quyết định:** engine thuần (`fx-revaluation-engine.ts`) tách khỏi IO; số chứng từ qua `fx-revaluation-voucher-rule.source.ts`.
10. **Lỗi:** `ACCOUNT_REQUIRED`, `RATE_REQUIRED`, `CURRENCY_REQUIRED`, `ALREADY_ISSUED`, `LATER_PERIOD_ISSUED`, `LATER_PERIOD_REVALUATION_EXISTS`, `PL_CARRIED_OVER`, `BOOK_LOCKED`, `NO_LINES`, `NOTHING_TICKED`.
11. **Test:** `fx-revaluation-engine.spec.ts` 16, `fx-revaluation.service.spec.ts` 33; FE có `__tests__`.
12. **Đề xuất:** (i) Hoàn thành guard "đã kê khai thuế" (TODO). (ii) `fx-revaluation.service.ts` 1258 dòng — nên tách theo giai đoạn (evaluate/build/save/delete). (iii) Spec còn Draft với NC chưa chốt trong khi code đã triển khai -> cập nhật spec/ghi nhận quyết định.

---

### G2-7 Kết chuyển lãi lỗ (profit-loss-carryover) — Chưa xác minh (có đủ tầng, mới đọc một phần)
**Phạm vi code:**
- proto: service `ProfitLossCarryoverService` (Lookup/Search/Get/GetDefaults/Preview/Save/Delete/DeleteMulti) — `acc-service/src/domains/profit-loss-carryover/profit-loss-carryover.controller.ts:27-77`
- service: `profit-loss-carryover.service.ts`, `profit-loss-carryover-engine.ts`, `...-voucher-rule.source.ts`, `...mappers.ts`
- BFF: `acc-bff/src/presentations/profit-loss-carryover/` (`GET /`, `GET defaults`, `GET preview`, `GET lookup-old`, `POST delete-multi`, `GET :membSlipNo`, `POST /`)
- FE: `acc-fe/src/features/accounting/profit-loss-transfer/` (ListView, Workspace, HeaderForm, DetailTable, Toolbar, `hooks/useProfitLossCarryover.ts`, `saveIssues.ts`, `__tests__`)
- spec: KHÔNG có `spec.md`; chỉ `acc-spec-kit/specs/006-sprint6/tong-hop/ket-chuyen-lai-lo/ACTA10150000_PLCarryover_{Analysis_Migration_Plan,NghiepVu}.md` + `test-cases.md` (và thư mục `danh-sach-ket-chuyen-lai-lo/`)

1. **Mục đích:** cuối kỳ/năm kết chuyển lãi/lỗ sang TK kết quả (legacy ACTA10150000), tạo một chứng từ kết chuyển.
2. **Yêu cầu:** từ tài liệu phân tích legacy (AMP §4.6 trích trong code); không có FR đánh số.
3. **Luồng:** chọn ngày chứng từ -> `preview` (nếu đã có chứng từ cùng ngày trả `existingSlipFound`, chỉ tính lại khi `confirmRecompute`) -> sửa dòng -> Lưu; xóa một/nhiều (`delete-multi`).
4. **FE:** list + workspace; ngày mặc định lấy từ năm tài chính trên header (`x-prdno`, `useProfitLossCarryover.ts:29`).
5. **BE:** `preview` (:382) kiểm `SLIP_DT`; `save` (:461) gọi `assertInOpenPeriod` và `assertNotLocked`, nhánh `!force` còn kiểm theo kỳ; `create`/`update`/`writeSlip`; xóa: `deleteExistingSlip`, `previewDeleteMulti` (`books_locked`/`not_found_or_invalid`), `deleteMulti` thử độc lập từng dòng. Engine dùng Decimal (`roundCarryoverAmt(amt: Decimal)`) — khác `slip-calc` dùng `Number` (xem G2-2).
6. **API:** REST như trên -> RPC cùng tên.
7. **Bảng:** `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_DAYSUM_T`, `AC_FINSTMT_ACC_AMT_T`, `AC_CLS_ACCT_T`, `AC_ACC_SBJ_T`, `AC_ORGZT_T`, `AC_PRDNO_T`.
8-10. Lỗi: `INVALID_DATE`, `BOOK_LOCKED`, `SLIP_DT_OUT_OF_PERIOD`; quy tắc kết chuyển (`createTreeRelation`, `mergeFormulaIntoArising`, `updateArisingAmountByAccount`, `computeCarryoverLines`) chưa đọc.
11. **Test:** `engine.spec` 3, `list.spec` 6, `save-currency.spec` 5 (tổng 14) — ít so với service ~2116 dòng cả domain; FE có `__tests__`.
12. **Đề xuất:** (i) Viết spec.md chuẩn (hiện chỉ có legacy analysis). (ii) Thêm test cho `create/update/writeSlip` và `computeCarryoverLines`. Cần đọc tiếp: `profit-loss-carryover.service.ts:461-800`, `profit-loss-carryover-engine.ts:402-414`.

---

### G2-5 Chứng từ khác (other-slip, import, list) — Chưa xác minh (có đủ tầng, chưa kiểm FE/route)
- **Mục đích:** nhập chứng từ kế toán tổng hợp tự do, import Excel, danh sách.
- **Code:** `acc-service/src/domains/other-slip/other-slip.service.ts` (1051 dòng; `save`:306, `checkSaveWarnings`:336, `validateAndPrepare` gọi `assertInOpenPeriod`:396 + `assertNotLocked`:402, `create` dùng `resolveVoucherNo`:524, `delete`:753, `previewDelete`:849, `assertMutable`:897); `other-slip-import/` (service 583, rules 571, repository 400; `isLocked` ở :558); `other-slip-list/` (service 140); BFF `acc-bff/src/presentations/{other-slips,other-slip-import,other-slip-list}` (`accounting/other-slips`, `.../import-excel`, `accounting/other-slip-list`); FE `acc-fe/src/features/accounting/{other-slips,other-slip-list}`; spec `acc-spec-kit/specs/005-sprint5/tong-hop/{chung-tu-khac,danh-sach-chung-tu-khac}`, `006-sprint6/nhap-excel-chung-tu-khac`.
- **Bảng DB:** `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_SYS_AUTOID` (suy ra từ hàm dùng chung).
- **Test:** other-slip 7 (service) + 2 (controller), import rules 11 + service 11 + validation 3 + paging 1, list 6.
- **Lưu ý:** là domain hiếm hoi dùng cả `assertInOpenPeriod` lẫn `assertNotLocked` cho save; có `previewDelete`. Chưa mở FE/spec nên chưa kiểm route/nút FE -> API.

---

### G2-8 Kết chuyển số dư cuối năm / cash-out-exchange-rate / fx-period-guard — Một phần
- **closing-balance-carryforward:** FE `acc-fe/src/features/accounting/closing-balance-carryforward/{index.tsx,BalanceCarryforwardModal.tsx}` dùng `useGenerateOpeningBalanceFromClosing` và `useGenerateOpeningInventoryFromClosing`; backend KHÔNG có domain riêng mà nằm trong `acc-service/src/domains/opening-balance/` (`generateOpeningBalanceFromClosing` :2074, `closing-balance.repository.ts`); BFF `POST generate-from-closing` (`opening-balance.controller.ts:452`). Lỗi: `SOURCE_YEAR_REQUIRED`, `YEAR_NOT_DECLARED`, `ACCT_TYPE_INCOMPATIBLE`, và `ACCT_TYPE_88_NOT_SUPPORTED` trả `UNIMPLEMENTED` (chế độ TT88 chưa làm). Spec: không có `spec.md`, chỉ `006-sprint6/tong-hop/ket-chuyen-so-du-cuoi-nam/ACTA20250000_ClosingBalance_*.md` + test-cases. Domain `opening-balance` không có tham chiếu khóa sổ. Test riêng cho generate-from-closing [Chưa xác minh].
- **cash-out-exchange-rate:** `acc-service/src/domains/cash-out-exchange-rate/cash-out-exchange-rate.service.ts` (`loadPeriod`:81, `checkAppliedRuns`:128, `run`:164 với `CURRENCY_REQUIRED`, `MODE_NOT_MONTH_END`, `FX_ACCOUNT_MISSING`, `BOOK_LOCKED`:215, `RUN_IN_PROGRESS` ABORTED:219, `applyAdjustments`:387); test service 33 + `cash-out-rate-engine.spec.ts` 26; FE `acc-fe/src/features/accounting/cash-out-exchange-rate`; spec `006-sprint6/tong-hop/tinh-ty-gia-xuat-quy` (FR-012 chặn khi khóa sổ).
- **fx-period-guard:** `slip-common/fx-period-guard.ts` — chặn tạo/sửa chứng từ thu/chi ngoại tệ khi đã có chứng từ đánh giá lại E30 cùng loại tiền cho tháng đó hoặc sau (`assertFxCreateAllowed`, `assertFxEditAllowed`, `assertNoIssuedFxRevaluation`; `hasFxRelevantChange` chỉ kiểm khi thay đổi liên quan FX). Dùng trong bank-receipt/payment/customer-receipt/vendor-payment, cash-payment (+import), cash-out-exchange-rate (danh sách bị cắt — chưa xác minh đủ 7 loại phiếu theo spec 007 `kiem-soat-chung-tu-ngoai-te-sau-dong-ky`; cash-receipt và sales-customer-receipt chưa thấy rõ). Test `fx-period-guard.spec.ts` 21.

---

### Chưa rõ / không xác minh được trong nhóm này
- Spec lõi chứng từ (list/save/delete) không tồn tại; hành vi suy từ code + proto comment.
- G2-2: `sales-journal.ts` (~700 dòng), `purchase-journal.ts`, `debt-offset.ts`, `bandRows` chưa đọc chi tiết.
- G2-3: FE `voucher-renumber/index.tsx` và `voucher-number-rule/index.tsx` chưa đọc; phân quyền chưa xác minh.
- G2-4: sales-slip / tool-acquisition / prepaid-expense có thật sự không chặn khóa sổ khi lưu (chưa mở repository ghi).
- G2-6: file .proto và `saveVoucher` chi tiết; logic FE.
- G2-7: logic engine và `writeSlip`; G2-5 FE/route; G2-8 test riêng generate-from-closing, độ phủ fx-period-guard đủ 7 loại phiếu.

---

## 5. Danh mục, số dư đầu kỳ, import Excel

Gốc: `clt-accounting/` (acc-proto, acc-service, acc-bff, acc-fe). Viết tắt `svc` = `acc-service/src/domains`, `bff` = `acc-bff/src`, `fe` = `acc-fe/src`.

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|----|-----------|-----------|----------------|
| G3-3 | Hệ thống TK / TK ngầm định / TK kết chuyển | Một phần | COA đủ tầng + 35 test; chuyển TK khi cha có dữ liệu (MSG_10850) trả TRANSFER_NOT_IMPLEMENTED; default-account và transfer-account không có test |
| G3-5 | Khung import Excel + import cụ thể | Một phần | Khung common-fe chạy, 23 màn FE; thiếu test cho Panel và 4 import (item, opening-*); 2 spec nhap-excel còn Draft |
| G3-1 | item / item-group / item-unit | Một phần | 24 RPC đủ tầng nhưng item, item-unit 0 test; item.service 1392 dòng; trùng RPC đơn vị tính |
| G3-2 | partner / partner-class / tra MST / merge | Một phần | 35 test (import, employee-object, merge helper); CRUD chính, partner-class, tax-lookup không test; TODO CORP_CODE ở partner.service.ts:127 |
| G3-4 | Số dư đầu kỳ (balance/inventory/construction/wip) | Một phần | 19 RPC opening-balance, 21 test; TT88 UNIMPLEMENTED; import/generate không test; 3 spec 003 còn Draft |
| G3-6 | bank, bank-account, company, organization, employee | Một phần | Đủ tầng cho bank-account/company; organization/employee chỉ Get+Create; logic chưa đọc |
| G3-7 | cost-object, expense-*, investment-project, construction, cost-period | Một phần | Chỉ cost-object có test (19); các domain khác 0 test; logic chưa đọc |
| G3-8 | tax-rate ... acc-common | Một phần | Chỉ acc-common có test (5); formula-setting 11 RPC không test; logic chưa đọc |

---

### G3-3 Hệ thống tài khoản, tài khoản ngầm định, tài khoản kết chuyển — Một phần
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/{chart-of-accounts,default-account,transfer-account}/service/v1/*.proto`
- service: `svc/chart-of-accounts/` (controller 7 RPC, service 579 dòng, `-import.service.ts` 509 dòng, `-import.constants.ts`), `svc/default-account/` (6 RPC), `svc/transfer-account/` (6 RPC); repo `infrastructure/postgresql/repositories/{chart-of-account,default-account,transfer-account}.repository.ts`
- BFF: `bff/presentations/{chart-of-accounts,default-account,transfer-account}/`, `bff/domains/{default-account,transfer-account}/*.usecase.ts`
- FE: `fe/features/accounting/{chart-of-accounts,default-account,transfer-account}/`, `fe/services/api/defaultAccounts.ts`
- spec: `acc-spec-kit/specs/001-accounting-sprint1-foundation/master-data/chart-of-accounts-{account-list,default-accounts,transfer-accounts}/spec.md` (+ `ACMA20100000_ChartOfAccounts_Analysis_Migration_Plan.md`, `ACMA20200000_TransferAccounts_Analysis_Migration_Plan.md`, `test-cases.md`)

1. **Mục đích:** quản lý cây hệ thống tài khoản theo chuẩn kế toán (TT200/TT99, cột `acctTypeCd`), cấu hình "tài khoản ngầm định" theo loại định khoản (jnlyTp/jnlyDtlCd) cho các phiếu, và cặp tài khoản kết chuyển cuối kỳ (bảng `AC_CLS_ACCT_T`).
2. **Yêu cầu:** spec 001 account-list có 5 User Story (xem cây, thêm con, sửa, xóa, tìm kiếm), FR-016a (hai tùy chọn đối tượng cùng bật → dùng chung một cột Bắt buộc Nợ/Có). Quy tắc R4 (độ sâu tối đa 3, chuẩn '99' là 4, MSG_10022), R7 (mã con bắt đầu bằng mã cha, MSG_10037/10304/10646), R9 (cha đã có phát sinh, MSG_10110/10850), R12 (cờ theo dõi cần phía Nợ/Có, MSG_10409), R20–R22 (xóa, MSG_10020/10021/10106-8) — trích trong chú thích `chart-of-accounts.service.ts:237-300,517-542`. Default-account spec FR-001..006 (hiển thị, đổi ánh xạ, từ chối TK không tồn tại, cảnh báo thiếu). Transfer-account: legacy ACMA20200000.
3. **Luồng người dùng:** `chart-of-accounts/index.tsx` gồm SearchSection / TableSection (cây) / FormSection + nút mở `ChartOfAccountsImportExcel` (store `closeImportExcel`); `default-account/index.tsx` chọn loại định khoản → chi tiết → sửa TK Nợ/Có, chọn dải TK (`RangeAccountSearchModal`), reset dải, "Khởi tạo lại" (`useInitDefaultAccounts`, dòng ~259/377); `transfer-account/index.tsx` + `FormDrawer.tsx` + `SelectAccountModal`.
4. **Frontend:** zustand store (`chart-of-accounts/store.ts`), export Excel (`export/exportChartOfAccounts.ts`), import có `coaColumnMeta.ts`, `coaImportValidation.ts`, `coaDataLists.ts`. Test FE duy nhất: `__tests__/banjeSideLabels.test.ts`.
5. **Backend:** `createReject('CHART_OF_ACCOUNTS')` → mã lỗi gRPC + reason. Service tính `acctTypeCd` theo tenant, `maxLevelFor()` (`import.constants.ts:17`). `usage()` kiểm tra phát sinh/số dư đầu kỳ trước khi cho thêm con/xóa. Khi sửa TK có `DEF_ACCT` thì cập nhật `AC_STND_JNLY_T` (`chart-of-account.repository.ts:904-910`). `initDefaultAccounts` thực hiện DELETE + INSERT từ bảng seed, `rows===0` → ném `SEED_NOT_FOUND` để rollback giao dịch của request (`default-account.service.ts:209-231`; tương đương legacy USP_ACMA20250000_STND_JNLY_INIT).
6. **API:** `GET/POST accounting/chart-of-accounts`, `GET :code/usage`, `PUT/DELETE :code`, `POST import-excel/validate` → `ValidateChartOfAccountsImport`, `POST import-excel/save` → `ImportChartOfAccounts`, (controller BFF dòng 35-189; RPC `chart-of-accounts.controller.ts:27-63`). `accounting/default-accounts`: `GET` (GetRecordingTypes), `POST init` (InitDefaultAccounts), `GET :jnlyTp/details`, `GET .../default-range`, `PUT .../:jnlyDtlCd`, `POST .../reset-range`. `accounting/transfer-accounts`: `GET`, `POST check-duplicate`, `GET/PUT/DELETE :clsCd`, `POST`.
7. **Bảng:** `AC_ACC_SBJ_T` (TK), `AC_ACC_SBJ_SYS_T`/`AC_ACC_SBJ_SYS_RELA_T` (hệ thống chuẩn và quan hệ), `AC_STND_JNLY_T` (ngầm định), `SY_CODE_T` + `SY_SYS_LANGUAGE_SY_CODE` (tên loại định khoản, cha `SY_0044`), `AC_CLS_ACCT_T` (kết chuyển, JOIN `AC_ACC_SBJ_T` để kiểm TK còn hiệu lực).
8. **Phân quyền:** menu import `BIMA20100000` (`import.constants.ts:9`); phân quyền chung theo UserContext (không thấy guard riêng ở service) [Giả định].
9. **Quyết định:** import là upsert theo từng dòng, KHÔNG di chuyển tài khoản (chỉ ghi đè thuộc tính sửa được; sửa so với legacy dùng batch @@ROWCOUNT làm rơi dòng mới) — `import.service.ts:100-130`; thứ tự cha trước con; giới hạn `EXCEL_IMPORT_MAX_ROWS` (test dùng 3001 dòng); `field` lỗi phải là tên cột SCREAMING_CASE để FE `annotateRowsWithErrors` map. Transfer-account fix B5: kiểm tra trùng cả khi UPDATE (`transfer-account.service.ts:195`).
10. **Lỗi:** COA `CODE_REQUIRED, NAME_REQUIRED, PARENT_REQUIRED, CODE_TOO_SHORT, CODE_PREFIX, SPECIAL_CHARS, MAX_LEVEL, DUPLICATE_CODE, PARENT_HAS_DATA, FLAG_SIDE_REQUIRED, FX_DATA_INCONSISTENCY, OBJECT_GROUP_DATA_INCONSISTENCY, SYSTEM_ACCOUNT, LEVEL1_ACCOUNT, HAS_CHILDREN, HAS_DATA/HAS_TRANSACTIONS/HAS_OPENING_BALANCE`; import có 15 mã `COA_IMPORT_*` (VALIDATION_FAILED, DUPLICATE_IN_FILE, PARENT_NOT_FOUND, LEVEL_MISMATCH, FLAG_SIDE_NOT_ALLOWED, ENUM_INVALID, TOO_MANY_ROWS…). Default: `SEED_NOT_FOUND`, `NOT_FOUND`. Transfer: `ORG_ACC_NOT_ACTIVE`, `TRG_ACC_NOT_ACTIVE`, `DUPLICATE_SEQ(_CODE)`, `ROW_DELETED`.
11. **Test:** `chart-of-accounts.service.spec.ts` (534 dòng) + `chart-of-accounts-import.spec.ts` (11 case: 3001 dòng, trùng trong file, upsert, bug cha cấp 1, tiền tố, vượt cấp chuẩn 200 vs 99, cờ-phía, ghi 0 dòng khi lỗi, cha trước con) — tổng 35 `it`. `default-account` và `transfer-account` KHÔNG có `*.spec.ts` (không tìm thấy test ở `acc-service/test` hay nơi khác theo grep); FE chỉ 1 test.
12. **Thách thức:** (a) R9 chuyển tài khoản khi cha có phát sinh trả `TRANSFER_NOT_IMPLEMENTED` (`chart-of-accounts.service.ts:290-295`) — chặn nghiệp vụ so với legacy MSG_10850 (~40 bảng, "Phase 7"). (b) `default-account.service.ts` còn nhánh `DB_MOCK === 'true'` với dữ liệu mock cứng (`mockRecordingTypes`) lẫn trong service sản xuất. (c) Thiếu test cho `initDefaultAccounts` (thao tác DELETE+INSERT phá hủy) và cho validate cặp TK kết chuyển. Đề xuất: viết spec cho 2 domain này, tách mock ra khỏi service.

---

### G3-5 Khung import Excel dùng chung + các import cụ thể — Một phần
**Phạm vi code:**
- khung FE: `clt-common/clt-common-fe/src/components/import-excel/` (`ImportExcelPanel.tsx` 1119 dòng, `ImportExcelDialog.tsx`, `hooks/{useExcelParser,useImportExcelState,useValidation,useImportSave}.ts`, `validation/{pass1Rules,pass2Rules,serverStage}.ts`, `utils/generateExcelTemplate.ts` 746 dòng, `workers/excelParser.worker.ts`, `README.md`)
- nối vào app: `clt-accounting/acc-fe/src/bootstrap.tsx:9` gọi `setupCommonFe()` (`acc-fe/src/lib/setupCommonFe.ts`); `acc-fe/src/components/common/import-excel/index.ts` chỉ là shim `export * from '@clt-office/common-fe'`
- import cụ thể (service): `svc/{chart-of-accounts,bank-account,cost-object,partner,opening-inventory,opening-construction,opening-wip}/*-import.{constants,service}.ts`; item: RPC `ImportItems` (`svc/item/item.controller.ts:149`); opening-balance: RPC `ImportOpeningBalance` (`opening-balance.controller.ts:156`)
- BFF: mỗi controller có `POST import-excel/validate` và `POST import-excel/save` (chart-of-accounts, bank-account, cost-object:94/102, item:208/220, partner, opening-*), FE 23 màn `*ImportExcel.tsx` (liệt kê trong `acc-fe/src/features/accounting/**/import/`)
- spec: `acc-spec-kit/specs/002-accounting-sprint2-tenant-admin/nhap-excel/*` (6 thư mục) và `specs/003-sprint3/nhap-excel/*` (4 thư mục); thiết kế cost-object: `my_documents/06082026/CostObject_ImportExcel_{Design,Decision_Log,Implementation_Plan}.md`, `ImportExcel_CoA_vs_Partner_Comparison.md`

1. **Mục đích:** một khung nhập Excel duy nhất cho mọi danh mục/số dư đầu kỳ/phiếu: tải mẫu → mở file → xem trước/sửa → Verify → Save.
2. **Yêu cầu:** trạng thái ghi trong spec — Done: nhap-excel-danh-muc-tai-khoan, nhap-excel-so-du-dau-ky, nhap-excel-tai-khoan-ngan-hang, danh-muc-doi-tuong-tap-hop-chi-phi (DEV-055), chi-phi-dang-do-cong-trinh-dau-ky, nhap-excel-danh-muc-vat-tu-hang-hoa, ton-kho-dau-ky; **Draft**: nhap-excel-doi-tac, chi-phi-dang-do-theo-doi-tuong-THCP. Quy tắc: tối đa 3000 dòng (`EXCEL_IMPORT_MAX_ROWS`, `acc-service/src/constants/app.constants.ts:9` đồng bộ với `IMPORT_EXCEL_MAX_ROWS` ở `useExcelParser.ts:17`); lưu all-or-nothing.
3. **Luồng:** Download Template → Open Excel → Verify → Save; Save chỉ bật sau Verify thành công, sửa/xóa dòng hoặc đổi chi nhánh làm Verify "cũ" (README); có "Download Data" kèm cột lỗi `__IMPORT_ERRORS__`, tên `_errors.xlsx`/`_data.xlsx`.
4. **Frontend:** parse trong Web Worker; Pass 1 tại FE (bắt buộc, độ dài, số, ngày, scale thập phân) — nếu Pass 1 lỗi thì không gọi server, trừ khi `serverStageRunsWithLocalErrors` (`validation/serverStage.ts`); Pass 2 gửi server theo lô 500 dòng, FE cộng offset `rowIndex`. App tiêm HTTP qua `configureImportExcelHttp({...http, get: ...})`; mẫu Payroll dựng tại FE (`PAYROLL_TEMPLATE_URL`), còn lại lấy từ BFF.
5. **Backend:** mỗi domain có `*-import.constants.ts` (menu code `BIMAxxxxxxx0`, `FIRST_EXCEL_ROW_NUMBER=5`, bảng mã lỗi `<X>_IMPORT_*`) + `*-import.service.ts`. COA = upsert theo dòng (không di chuyển TK); bank-account = insert-only (MSG_10033), lỗi nếu mã đã tồn tại, tự điền `FIRM_ACC_NO` từ mã firm-banking (`bank-account-import.service.ts:101-125,197`); cost-object gom nhiều dòng cùng mã thành 1 master (đếm master, không đếm dòng) và chỉ nhận ITM_KND 102.
6. **API:** `POST accounting/<resource>/import-excel/validate` → RPC `Validate<X>Import`; `.../import-excel/save` → RPC `Import<X>`. Ngoại lệ: opening-balance dùng một RPC `ImportOpeningBalance` cho cả hai route (BFF `opening-balance.controller.ts:411-433`, tham số kỳ đi bằng query vì payload dialog không có chỗ); item chỉ thấy RPC `ImportItems` (không thấy `Validate…Import` riêng trong controller service — nên đọc `item.controller.ts:149` xem validate chạy thế nào).
7. **Bảng:** theo domain (AC_ACC_SBJ_T, AC_BANK_ACC…, cost-object…) — chi tiết ở các mục G3 khác.
8. **Phân quyền:** `menuCode` trong request (vd COA `BIMA20100000`, cost-object `BIMA10380000`) — cần khớp ở FE/BFF/service (nêu trong plan DEV-055).
9. **Quyết định:** `field` của lỗi phải là SCREAMING_CASE `dbColumnName` để FE `annotateRowsWithErrors` tìm cột; tách khung khỏi acc-fe sang `@clt-office/common-fe` (shim giữ đường dẫn cũ); resource guard một lỗi `TOO_MANY_ROWS` rồi dừng; tra cứu tham chiếu một lần cho cả lô (test "looks each reference set up once", `bank-account-import.spec.ts:273`).
10. **Lỗi:** `<X>_IMPORT_REQUIRED/ENUM_INVALID/DUPLICATE_IN_FILE/DUPLICATE_CODE/TOO_MANY_ROWS/MAX_LENGTH/VALIDATION_FAILED`, lỗi theo dòng `{rowIndex, field, errorCode, message}`; save re-validate và từ chối cả lô nếu có lỗi.
11. **Test:** common-fe 4 file (`pass1Rules`, `serverStage`, `generateExcelTemplate.errorColumn`, `downloadFileName`; 18 `it`) — `ImportExcelPanel`/hooks/worker KHÔNG có test. Service: `chart-of-accounts-import.spec.ts` (11), `bank-account-import.spec.ts` (~18), `cost-object-import.spec.ts` (~19), `partner-import.spec.ts`, `opening-wip-import.spec.ts` (1 test theo đếm `it(`); KHÔNG có spec cho `item` import, `opening-balance`, `opening-inventory`, `opening-construction` import. Plan DEV-055 ghi "acc-fe không có test framework" (có thể đã lỗi thời vì FE có `banjeSideLabels.test.ts`).
12. **Thách thức:** (a) mỗi domain tự lặp lại ~500 dòng service + constants; chưa có lớp base cho "row-cap/duplicate/lookup-cache". (b) Plan cost-object còn trỏ `acc-fe/src/components/common/import-excel/` (đã là shim) — tài liệu lệch code. (c) Spec nhap-excel-doi-tac và THCP vẫn Draft dù code đã có `PartnerImportExcel.tsx`/`partner-import.spec.ts` — nên cập nhật trạng thái spec. (d) Thiếu test cho 4 import service lớn (item, opening-*) và cho `ImportExcelPanel` 1119 dòng.

---

### G3-1 Vật tư/hàng hóa: item, item-group, item-unit — Một phần
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/{item,item-group,item-unit}/service/v1/*.proto`
- service: `svc/item/` (controller 24 RPC; `item.service.ts` 1392 dòng), `svc/item-group/` (5 RPC), `svc/item-unit/` (4 RPC); repo `repositories/item{,-code-ops,-detail,-group,-group-link,-image,-unit}.repository.ts`
- BFF: `bff/presentations/{item,item-group,item-unit}/` (item controller ~25 route)
- FE: `fe/features/accounting/item/{index.tsx,store.ts,form-drawer,import,change-code-modal,merge-item-modal}`, `item-group/{index,FormDrawer,treeRows,useItemGroupDelete}`, `item-unit/{index,itemUnitColumns}`
- spec: `acc-spec-kit/specs/001-accounting-sprint1-foundation/master-data/{inventory-items,item-master-management,item-group-management,inventory-item-groups,inventory-units-of-measure}/spec.md`, `ACMA10350000_Item_Analysis_Migration_Plan.md`, `docs/Item/`; legacy ACMA10350000/ACMA10360000; import: `specs/003-sprint3/nhap-excel/nhap-excel-danh-muc-vat-tu-hang-hoa` (Done)

1. **Mục đích:** danh mục vật tư kèm các khối chi tiết (chiết khấu theo SL, quy cách/thuộc tính, đơn vị quy đổi), nhóm vật tư dạng cây và đơn vị tính.
2. **Yêu cầu:** spec item-master FR-001..FR-030+: bắt buộc mã/tên/tính chất (MSG_10133), trùng mã không phân biệt hoa thường (COMM_023), cấm `'` và `|` (MSG_10304), chặn đổi tính chất khi đã phát sinh (MSG_10028), khóa mã khi sửa, ẩn/hiện trường theo tính chất (Dịch vụ), quy cách (MSG_10640/10641), lưu nguyên tử (FR-026), xóa nhiều kèm kiểm tra phát sinh (MSG_30016, MSG_6581). Item-group: R5–R18 (MSG_10133/10599/10600/10605/10606/10607/10601).
3. **Luồng:** `item/index.tsx` danh sách lọc theo TK kho/nhóm; drawer thêm/sửa; modal Đổi mã (`change-code-modal`), Gộp mã (`merge-item-modal`); import Excel; ảnh sản phẩm; bảng giá bán nhiều mức.
4. **Frontend:** zustand `store.ts`; nhóm cây qua `treeRows.tsx`; xóa nhóm `useItemGroupDelete.ts`. Không có file test FE nào trong 3 thư mục (find `*.test.*` rỗng).
5. **Backend:** `ItemService` tự định nghĩa `reject()` ném `RpcException` với `message=JSON{type,details,domain:'ACC'}` (`item.service.ts:150`) — khác `createReject` dùng ở domain khác. Xóa: `findUsedCodesSafe` (`:158-176`) nếu truy vấn "đã phát sinh" lỗi thì coi mọi mã là `uncertain` và KHÔNG xóa (mặc định an toàn FR-044), trả `deletedCds/blockedCds/uncertainCds` (`:689-706`). Đơn vị quy đổi: dòng trống bị loại, dòng thiếu báo lỗi (`:464-513`). Import: làm tròn half-even (`roundHalfEven`), chặn `'`/`|` trong ITM_CD (MSG_10137) và chiết khấu >100% (MSG_10047) tại `:1136-1146`.
6. **API (BFF → RPC):** `GET /` GetListItem; `filter-options`; `check-code`; `check-attribute-usage`; `:itmCd/detail`; `POST/PUT :itmCd/DELETE` Create/Update/DeleteItems; `:itmCd/image` Get/SaveItemImage; `units`, `units/check-name`, `DELETE units/:unitCd` (ListItemUnits/SaveItemUnit/CheckUnitName/DeleteItemUnit); `PUT sales-price`; `code-change/{validate,apply}`, `code-combine/{validate,apply}`; `import`, `import-excel/{validate,save}` → ImportItems; `warehouses`, `spec-codes`, `vat-rates`, `accounts`. Lưu ý đơn vị tính có hai nơi: 4 RPC trong `ItemService` và domain `item-unit` riêng (4 RPC) — trùng chức năng [Giả định: do tách dần].
7. **Bảng:** `PM_ITEM`, `PM_ITEM_GROUP`, `PM_ITEM_GROUP_LINK`, `PM_ITEM_UNIT`, `AC_CONVERSION_UNIT`, `AC_ITM_PURCSALE_T`, `AC_SVC_PURCSALE_T`, `PM_BOM_T`, `PM_OPN_INVN_T`, `PM_STO`, `SY_CODE_T`, `SY_SYS_LANGUAGE_SY_CODE` (từ các repository item*).
8. **Phân quyền:** `this.tenant` từ UserContext; không thấy kiểm tra quyền chức năng riêng [Giả định].
9. **Quyết định:** xóa theo mặc định an toàn; item-group có luồng xác nhận hai bước khi cha đã có vật tư (`PARENT_HAS_ITEMS`); nhóm hệ thống bị khóa (`SYSTEM_GROUP_LOCKED/UNDELETABLE`); chống vòng cây (`CIRCULAR_PARENT`); tra nhóm theo tenant (SEC-04, test duy nhất của item-group).
10. **Lỗi:** item-group `CODE_REQUIRED, NAME_REQUIRED, SPECIAL_CHARS, DUPLICATE_CODE, PARENT_HAS_ITEMS(_EDIT), CIRCULAR_PARENT, GROUP_HAS_CHILDREN, GROUP_HAS_ITEMS`; item-unit `NAME_REQUIRED, DUPLICATE_NAME, ALL_IN_USE`; item dùng `type` tự do (xem `:372-513,578-670,775-957`).
11. **Test:** `item` KHÔNG có spec (grep `ItemService` trong `*.spec.ts` không ra); `item-unit` không có; `item-group.service.spec.ts` chỉ 1 case (tenant scope). Có test-cases.md/xlsx trong spec nhưng không thấy test tự động tương ứng. Nghĩa là 24 RPC, ~1400 dòng logic nghiệp vụ (đổi/gộp mã, import, quy đổi) chưa có test tự động.
12. **Thách thức:** (a) rủi ro hồi quy cao ở `applyCodeChange/applyCodeCombine` (cập nhật nhiều bảng) vì không có test. (b) `item.service.ts` 1392 dòng nên tách import/code-ops/unit. (c) trùng RPC đơn vị tính giữa item và item-unit. (d) `reject` riêng khác chuẩn `createReject` làm FE khó map lỗi thống nhất.

---

### G3-2 Đối tác (partner, partner-class), tra cứu MST, gộp đối tác — Một phần
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/{partner,partner-class}/service/v1/*.proto`
- service: `svc/partner/` (`partner.service.ts` 1078 dòng, `employee-object.service.ts`, `partner-import.constants.ts`, `merge/partner-merge.{service,balance,fold}.ts`), `svc/partner-class/` (4 RPC); repo `repositories/partner*.repository.ts`, `customer-merged.repository.ts`
- BFF: `bff/presentations/partner/partner.controller.ts` (13 route), `bff/domains/partner/{partner.usecase.ts,tax-lookup.service.ts,partner-import.constants.ts}`
- FE: `fe/features/accounting/partners/{index.tsx,components/{partner-form/PartnerModal.tsx,PartnerClassModal.tsx,import/},helpers,hooks}`, `fe/services/api/partners.ts`
- spec: `acc-spec-kit/specs/001-accounting-sprint1-foundation/master-data/business-partners/{spec.md,ACMA10200000_Partner_Analysis_Migration_Plan.md,ACMA10200000_Partner_ImportExcel_Analysis_Migration_Plan.md}`, `specs/002-.../nhap-excel/nhap-excel-doi-tac/spec.md` (Status: Draft)

1. **Mục đích:** quản lý đối tượng khách hàng/NCC/nhân viên (`SH_CUST_T`), người liên hệ, hạn mức công nợ, tra cứu MST, gộp mã trùng, nhập Excel.
2. **Yêu cầu:** legacy ACMA10200000; R6 bắt buộc `custCd/custNm/custType/corpPersType` (MSG_10133); R23 tra cứu MST (ACCommon.GetInfoTaxCode). Spec chính có 1 User Story (CRUD danh mục đối tác) + Edge Cases + FR.
3. **Luồng:** `partners/index.tsx` danh sách → `PartnerModal` thêm/sửa (nút tra MST gọi `GET tax-lookup`), `PartnerClassModal` chọn phân loại, gộp đối tác (`POST merge`), đối tượng nhân viên (`employee-objects`), import Excel.
4. **Frontend:** `services/api/partners.ts` gọi `/partners/*`; `shared/tax-code-status/taxCodeStatus.ts` + `purchase-slip/slipPreSaveAsync.ts` dùng kết quả tra MST để cảnh báo MST không hoạt động trên phiếu mua.
5. **Backend:** `PARTNER_*` reject (create: thiếu trường, MST sai, loại nhân viên không được tạo ở đây `PARTNER_TYPE_EMPLOYEE_NOT_ALLOWED`, trùng mã). `mergePartners` (`partner.service.ts:832-925`): kiểm tra mã cuối tồn tại, ít nhất 1 mã cũ, cấm gộp nhân viên, chặn nếu mã cũ đã phát hành hóa đơn (`MERGE_PARTNER_ISSUED_INVOICE`), rồi `repointTransactions` (chuyển chứng từ sang mã mới, nhiều bảng: AC_EINV_H_T, AC_TAX_H_T, AC_TRANSFER_H_T, AC_AUTO_DEBT_RECONCILIATION_T, số dư đầu kỳ AC_CUST_INIT_CROV_T/AC_EXCH_CUST_INIT_CROV_T, AC_FINSTMT_ACC_AMT_T…), `custEmpRepo.repointToFinalPartner`, lưu vết `customerMergedRepo.archive`, xóa mã cũ `deleteByPairs`. **TODO `partner.service.ts:127`** (Phase 2 plan ACMA10200000): chỉ lọc theo `CORP_CODE`, KHÔNG lọc `MEMB_BUSNPERS_NO` vì dữ liệu thật cho thấy 1 CORP_CODE gắn nhiều MEMB_BUSNPERS_NO (vd '1001' có 5 giá trị) — invariant dữ liệu chưa làm rõ.
6. **API:** `GET/POST accounting/partners` (GetPartners/CreatePartner), `PUT/DELETE :id`, `POST merge` (MergePartners), `GET :custCd/cust-emps` (GetListCustEmp), `POST debt-limits` (GetPartnerDebtLimits), `GET/POST/PUT employee-objects`, `POST employee-objects/delete`, `POST import-excel/{validate,save}` (ValidatePartnerImport/ImportPartners), `GET tax-lookup` (không gọi gRPC — BFF tự gọi HTTP ngoài). Partner-class RPC: GetListPartnerClass/ListPartnerClass/SavePartnerClass/DeletePartnerClass.
7. **Bảng:** `SH_CUST_T`, `SH_USER_CLSF_T`, `SY_BANK_T`, `VIRTUAL_ACCOUNT`, `AC_ACC_SBJ_T`, `AC_CUST_INIT_CROV_T`, `AC_EXCH_CUST_INIT_CROV_T`, `AC_EXCH_MNGSUM_T`, `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_SALE_H_T`, `AC_PURCSALE_H_T`, `AC_TAX_H_T`, `AC_CSBK_H_T`, `AC_PRDNO_T`, `SY_CODE_T`.
8. **Tra cứu MST:** `acc-bff/src/domains/partner/tax-lookup.service.ts:31-74`: proxy POST `[taxCode]` tới API nội bộ InfoERP (URL từ env `TAX_LOOKUP_API_URL`, header `token` từ env `TAX_LOOKUP_API_TOKEN`; không in giá trị), timeout 10 s; thiếu env, lỗi hoặc timeout → trả `null` → route trả `{found:false}` để form vẫn dùng được (chỉ log status HTTP). Kết quả: `taxCode, companyName, address, status` (`tthai` '00' hoạt động, '40' cảnh báo), `operatingStatusText`. Route chỉ cần `taxCode` query; không thấy cache hay giới hạn tần suất [suy ra từ code].
9. **Quyết định:** nhân viên (`CUST_TYPE='4'`) tách khỏi CRUD đối tác thành "employee-objects"; tên nhân viên lấy từ com-service (test: "checks the responsible employee against com-service"); lỗi chèn liên hệ sau master được ném để interceptor rollback.
10. **Lỗi:** xem mục 5; update: `MEMB_BUSNPERS_NO_REQUIRED, PARTNER_NOT_FOUND`; merge: `FINAL_PARTNER_*`, `MERGE_AT_LEAST_ONE_OTHER_REQUIRED`, `MERGE_OLD_PARTNERS_NOT_FOUND`.
11. **Test:** 4 spec/35 `it`: `partner-import.spec.ts` (8), `employee-object.service.spec.ts` (~11), `merge/partner-merge.{balance,fold}.spec.ts`, `repositories/partner-merge.repository.spec.ts`. KHÔNG có spec cho CRUD chính (`createPartner/updatePartner/deletePartner/getPartners`), `partner-class`, `tax-lookup.service.ts`, và `partner-merge.service.ts` (512 dòng, chỉ test phần tính toán thuần).
12. **Thách thức:** (a) TODO invariant CORP_CODE/MEMB_BUSNPERS_NO có thể làm lẫn dữ liệu giữa pháp nhân. (b) gộp đối tác sửa dữ liệu ở nhiều bảng nhưng thiếu test tích hợp của orchestrator. (c) tra MST gọi API ngoài đồng bộ trong request, không cache/retry; hỏng im lặng (chỉ log) nên người dùng không phân biệt "không tìm thấy" và "dịch vụ lỗi". (d) spec import đối tác vẫn Draft dù code đã có.

---

### G3-4 Số dư đầu kỳ: opening-balance, opening-inventory, opening-construction, opening-wip (+ tiền gửi kỳ hạn) — Một phần
**Phạm vi code:**
- service: `svc/opening-balance/` (`opening-balance.service.ts` 2599 dòng, controller 19 RPC, `closing-balance.repository.ts` 577 dòng, `opening-balance-mismatch.ts`, `opening-deposit-{date,validation,save}`), `svc/opening-inventory/` (6 RPC), `svc/opening-construction/` (7 RPC), `svc/opening-wip/` (6 RPC); repo `repositories/opening-{balance,inventory,construction,wip}.repository.ts`; migration `infrastructure/postgresql/migrations/1791500000000-OpeningTermDepositDetail.ts` (+ `migrations/__tests__/1791500000000-OpeningTermDepositDetail.spec.ts`)
- BFF: `bff/presentations/{opening-balance,opening-inventory,opening-construction,opening-wip}/`
- FE: `fe/features/accounting/{opening-balance,opening-balance-inventory,opening-construction,opening-wip}/` (opening-balance gồm `OpeningBalanceMasterPanel`, các Drawer/Modal chi tiết theo đối tượng/ngân hàng/thường/hóa đơn, `OpeningBalanceTermDepositTab.tsx`, `import/`, `export/`)
- spec: `specs/002-.../treasury-general-ledger/account-opening-balance/spec.md` (Done; legacy ACMA10450000), `specs/003-sprint3/nhap-so-du-ban-dau/{inventory-opening-balance,project-wip-opening-balance,wip-opening-balance-by-cost-object}/spec.md` (cả 3 **Draft**), `specs/002-.../nhap-excel/nhap-excel-so-du-dau-ky` (Done), `specs/008-sprint8/specs-sprint8-deposit/` (spec tiền gửi kỳ hạn; chỉ xác nhận thư mục, chưa đọc nội dung)

1. **Mục đích:** nhập số dư đầu kỳ tài khoản (kèm chi tiết theo đối tượng công nợ/BANJE, ngân hàng, hóa đơn, TK thường, tiền gửi kỳ hạn), tồn kho đầu kỳ, chi phí dở dang công trình và theo đối tượng THCP; có chức năng sinh từ số dư cuối kỳ năm trước.
2. **Yêu cầu:** spec account-opening-balance có bảng kịch bản: BANJE → breakdown theo đối tượng; cờ ngân hàng → theo TK ngân hàng; TK lá thường; TK tiền mặt 111* không breakdown; TK "chỉ Nợ/chỉ Có"; TK lưỡng tính; dòng chi tiết trống; tổng chi tiết lệch tổng hợp thì hỏi xác nhận. Quy tắc lệch (`opening-balance-mismatch.ts`): TK bị cờ ở phía nào khi có dòng chi tiết phía đó và tổng khác số master; TK cha không mang số; 111* không bị cờ (legacy ACMA10450000); ngoại tệ chỉ so khi tiền tệ khác VND.
3. **Luồng:** chọn năm tài chính (`ListFiscalYears`) → cây tài khoản + panel master → mở drawer/modal chi tiết theo loại TK → Lưu; tab Tiền gửi kỳ hạn; Import Excel; "Tạo từ số dư cuối kỳ" (`GenerateOpeningBalanceFromClosing`, `GenerateOpeningInventoryFromClosing`).
4. **Frontend:** `detailRowValidation.ts`, `amountFormat.ts`, `invoiceAmount.ts`, `openingBalanceTree.utils.ts`; có 5 file test FE trong 4 thư mục `opening-*` (đếm bằng find `*.test.*`).
5. **Backend:** mỗi RPC Save kiểm tra `BIZ_CD_REQUIRED/PRDNO_REQUIRED/ACC_SBJ_CD_REQUIRED/CUST_CD_REQUIRED`; `SAVE_BOTH_SIDES_FILLED` (nhập cả Nợ và Có), `BANH_OFFSET_EXISTS` (đã có đối trừ). `generateOpeningBalanceFromClosing` (`opening-balance.service.ts:2074`) chỉ cho loại TK tương thích (cùng loại, hoặc 200 sang 99) và **TT88 chưa hỗ trợ**: `reject(UNIMPLEMENTED,'ACCT_TYPE_88_NOT_SUPPORTED')` (`:2108`).
6. **API:** BFF `opening-balance.controller.ts` — import dùng chung RPC `ImportOpeningBalance` cho cả `import-excel/validate` (:411) và `import-excel/save` (:428); các RPC List/Save cho master, detail, partner-detail, dimension-detail, bank-detail, normal-detail, invoice-detail, term-deposit. Inventory/construction/wip: Get/Upsert/Delete + Validate/Import + `CheckOtherPrdnoExists` (construction/wip) + `ListCostAccounts` (construction).
7. **Bảng:** `AC_FINSTMT_ACC_AMT_T` (số dư TK), `AC_CUST_INIT_CROV_T` và `AC_EXCH_CUST_INIT_CROV_T` (số dư đối tượng, ngoại tệ), `AC_EXCH_INIT_CROV_T`, `AC_BANH_T` (đối trừ), `AC_GNR_SLIP_T`, `AC_ACC_SBJ_T`; tiền gửi kỳ hạn `AC_OPN_ACC_TERM_DEPOSIT_DETAIL_T` (migration thêm cột `SETTLEMENT_RATE`, `SETTLEMENT_EARLY_DAYS`, `SETTLEMENT_EXPECTED_INTEREST`, `SETTLEMENT_ACTUAL_INTEREST`... bằng `ADD COLUMN IF NOT EXISTS` và `CREATE TABLE IF NOT EXISTS`; down dùng `DROP COLUMN IF EXISTS`); tồn kho `PM_OPN_INVN_T` (+`PM_ITEM`, `PM_STO`, `AC_ATTRIBUTE_D_T`); công trình `PM_OPN_CNSTRTN_INPRG_T` (+`SH_CNSTRTN_T`); WIP `MF_PM_OPN_INPRG_T` (+`PM_COST_OBJECT`).
8. **Phân quyền:** theo tenant/`bizCd`; không thấy guard riêng [Giả định].
9. **Quyết định:** chi tiết tách theo 7 loại breakdown, mỗi loại một cặp RPC List/Save; migration idempotent; mismatch là cảnh báo hỏi xác nhận, không phải lỗi cứng.
10. **Lỗi:** các mã ở mục 5 + `ACCT_TYPE_INCOMPATIBLE`, `ACCT_TYPE_88_NOT_SUPPORTED`; import: mã theo từng `*-import.constants.ts` (chưa đối chiếu từng mã).
11. **Test:** opening-balance 4 spec/21 `it` (`currency-scope`, `mismatch`, `deposit-date`, `deposit-save`) — chỉ phủ mismatch, phạm vi tiền tệ, tiền gửi; **không test** các `saveOpeningBalance*` còn lại, `importOpeningBalance` (từ :1312, ~600 dòng), `generateOpeningBalanceFromClosing`. opening-inventory và opening-construction: 0 spec; opening-wip: 1 spec/2 `it` (import). Migration có spec riêng.
12. **Thách thức:** (a) `opening-balance.service.ts` 2599 dòng, 19 RPC nên tách theo loại breakdown/import/generate. (b) TT88 chưa hỗ trợ khi tạo từ cuối kỳ. (c) 3 spec Draft (inventory/WIP/project-WIP) lệch với code đã chạy — cần cập nhật trạng thái. (d) Khối import/generate (ghi nhiều bảng) gần như không có test. (e) Chưa đọc spec 008 tiền gửi để đối chiếu số dư đầu kỳ tiền gửi kỳ hạn.

---

### Nhóm LIGHT (G3-6, G3-7, G3-8)
Chỉ xác nhận cấu trúc tầng (RPC trong controller service, thư mục BFF/FE trùng tên, bảng từ `TABLES.*` trong repository trùng tên) và số test; CHƯA đọc logic nghiệp vụ CRUD, nên nội dung nghiệp vụ là **Chưa xác minh**; nhãn trạng thái dưới đây phản ánh độ đầy đủ tầng/test quan sát được.

### G3-6 bank, bank-account, company, organization, employee — Một phần
- **Mục đích:** danh mục ngân hàng, TK ngân hàng, công ty/năm tài chính, tổ chức, nhân viên.
- **Code chính:** `svc/bank` (2 RPC GetListBank/GetListComBank), `svc/bank-account` (10 RPC: List/Create/Update/DeleteBankAccounts, CheckBankAccountCode, ListBanks, ListCurrencies, ListFirmBankings, Validate/ImportBankAccounts; `bank-account.mapper.ts`; BFF+FE `features/accounting/bank-account` có import/export), `svc/company` (14 RPC: Create/Update/Delete/CheckDeleteCompany, CheckCorpCode, GetSelectableCompanies, VerifyCompanyAccess, HasFiscalYear, GetListFiscalYear/ValidateFiscalYear/SaveFiscalYear/DeleteFiscalYear; BFF+FE `company`), `svc/organization` (2 RPC GetListOrganization/CreateOrganization; chỉ BFF, không có FE trùng tên), `svc/employee` (2 RPC GetListEmployee/CreateEmployee; chỉ BFF). EmployeeObjectTracking: không tìm thấy dưới tên này; logic "employee-objects" nằm ở `svc/partner/employee-object.service.ts` (xem G3-2).
- **Bảng DB:** bank-account `SH_BANK_ACCT_T`, `SY_BANK_T`, `SH_FIRM_USER_T`; company `SH_CORP_T`, `AC_ORGZT_T`, `AC_PRDNO_T`, `AC_USER_GROUP`, `AC_MENU_USER_GROUP`...; organization `AC_ORGZT_T`; employee `SY_EMP_T`, `SH_CUST_T`, `AC_ORGZT_T`. Seed TT99 cho bank-account: chưa đọc.
- **Test:** bank-account 1 spec/19 `it` (chủ yếu import); company 3 spec/13 `it`; employee 1 spec/6 `it`; bank, organization: 0.
- **Lưu ý:** organization/employee chỉ có Get+Create (suy ra từ danh sách RPC, chưa thấy Update/Delete); bank chỉ đọc; chưa mở code CRUD để xác nhận logic.

### G3-7 cost-object, expense-item, expense-group, investment-project, construction (danh mục), cost-period — Một phần
- **Mục đích:** danh mục đối tượng tập hợp chi phí, khoản mục phí, nhóm khoản mục, dự án đầu tư, công trình, kỳ tính giá thành.
- **Code chính:** `svc/cost-object` (8 RPC, có import; BFF+FE `cost-object` có `import/`; spec Done DEV-055; 19 test), `svc/expense-item` (1 RPC `GetListExpenseItem`, chỉ BFF), `svc/expense-group` (3 RPC Get/Save/DeleteExpenseGroups; chỉ BFF), `svc/investment-project` (6 RPC; BFF+FE; bảng `AC_PROJECT`), `svc/construction` (3 RPC Get/Save/DeleteConstruction; BFF+FE; `SH_CNSTRTN_T`), `svc/cost-period` (3 RPC; chỉ BFF; `MF_COST_PRD_T`, `MF_CACL_*`). Legacy ACMA10370000, `docs/Expense Code/`.
- **Bảng DB:** cost-object `PM_COST_OBJECT`, `PM_COST_OBJECT_DETAIL`, `PM_ITEM`; expense-group (kiểm tra đang dùng) quét nhiều bảng phiếu (`AC_GNR_SLIP_T`, `AC_INTER_*_SLIP_T`, `AC_DEPRE_*`...); construction `SH_CNSTRTN_T`, `PM_CNSTRTN_RT_T`, `AC_CLS_ACCT_T`...
- **Test:** chỉ cost-object (19 `it`). expense-item, expense-group, investment-project, construction, cost-period: 0 spec.
- **Lưu ý:** expense-item không thấy bảng qua grep tên repository (có thể dùng repository khác, chưa xác minh); expense-item/expense-group/cost-period chưa thấy FE feature trùng tên (có thể nằm dưới tên khác, chưa tìm).

### G3-8 tax-rate, currency, payment-term, warehouse, invoice-template, common-code, system-code, env-setting, formula-setting, acc-common — Một phần
- **Mục đích:** cấu hình/danh mục nền: thuế suất, tiền tệ, điều khoản thanh toán, kho, mẫu hóa đơn, mã chung/mã hệ thống, thiết lập môi trường, công thức báo cáo, tiện ích chung.
- **Code chính (RPC / tầng):** tax-rate 4 RPC (CRUD; BFF+FE; `SY_TAX_RATE_H_T`); currency 1 RPC `GetUsedCurrencyCodes` (không có BFF/FE trùng tên; danh sách tiền tệ lấy qua `ListCurrencies` của bank-account — suy ra); payment-term 3 RPC (BFF+FE; `AC_PAYMENT_RULES`); warehouse 5 RPC (BFF+FE; `PM_STO`); invoice-template 6 RPC `FindList/FindOne/Create/Update/Remove/CheckDuplicate` (BFF + FE `invoice-templates`; `SY_ENV_BILL_T`); common-code và system-code 1 RPC mỗi cái (chỉ đọc, `SY_CODE_T` + `SY_SYS_LANGUAGE_SY_CODE`); env-setting 2 RPC Get/SaveEnvSettings (`SY_ENV_SET_T`); formula-setting 11 RPC (chỉ-số/dòng công thức, Note ref; `AC_NOTEFS_*`, `AC_ACC_SBJ_SYS_*`; chỉ BFF); acc-common 2 RPC `ListCommonCodes/IsDateBookLocked` (`AC_BOOK_LOCKED_H_T/D_T`).
- **Test:** acc-common 1 spec/5 `it`; tất cả còn lại 0 spec (tax-rate, currency, payment-term, warehouse, invoice-template, common-code, system-code, env-setting, formula-setting).
- **Lưu ý:** formula-setting có 11 RPC với thao tác Reset/Save hàng loạt nhưng không test; currency chỉ là hàm kiểm tra tiền tệ đã dùng — spec `configuration-currencies` (001) chưa đối chiếu; warehouse có `CheckWarehouseCode` và đọc `AC_GNR_SLIP_T`/`PM_ITEM` (chắc để kiểm tra đang dùng, chưa đọc code).

---

### Chưa rõ / không xác minh được trong nhóm này
1. Phân quyền chức năng (menu code, quyền theo vai trò) cho các danh mục: chỉ thấy `menuCode` trong import; chưa xác định guard ở BFF.
2. Logic CRUD của nhóm LIGHT (G3-6/7/8) chưa đọc; phần Seed TT99 bank-account, EmployeeObjectTracking, expense-item repository chưa tìm ra.
3. Spec 008 tiền gửi kỳ hạn (số dư đầu kỳ) chưa đọc; chỉ xác nhận migration và `opening-deposit-*`.
4. Chuỗi mã lỗi `*_IMPORT_*` của opening-inventory/construction/wip và logic `item` import (validate dùng RPC nào) chưa đối chiếu.
5. Chưa đối chiếu từng route BFF với RPC cho mọi domain (chỉ liệt kê theo controller); chưa chạy test (không thực thi lệnh test).

---

## 6. Tiền mặt, tiền gửi, tiền gửi có kỳ hạn

Đường dẫn gốc code: `clt-accounting/{acc-proto,acc-service,acc-bff,acc-fe}` (viết tắt SVC = `acc-service/src`, BFF = `acc-bff/src`, FE = `acc-fe/src`). Spec gốc: `acc-spec-kit/specs/008-sprint8/specs-sprint8-deposit/specs/008-sprint8-deposit-module/deposit-module/`.

### Bảng tổng hợp nhóm

| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|---|---|---|---|
| G4-8 | Tiền gửi có kỳ hạn end-to-end | Một phần | Code đủ 4 tầng + ~125 test; còn: migration 1791400000000 bị gỡ khỏi MR (commit 8e437af), 2 dạng AC_TERM_DEPOSIT_T, lọc NH/cột "số sổ đã tất toán" chưa làm, lối tắt `?termDeposit=1` không có nút gọi |
| G4-4 | Chi tiền gửi (bank-payment, B40) | Một phần | Đủ tầng + 89 test BE; Task 21 (E2E/so khớp legacy) chưa có bằng chứng; vài TODO FE; ngoài phạm vi: CMS fee, Habiro, MSG_80041, in |
| G4-6 | Danh sách thu/chi tiền gửi | Một phần | Dispatcher xoá lô đủ 7 loại; `CheckBankCashLedger` FE chưa nối; tasks.md không cập nhật; chỉ 8+13 test |
| G4-5 | B10 / B20 / B50 / S70 | Một phần | B10, B20 có test dày (81/92); B50 (9 test) và S70 (9 test) thiếu test service; doc-comment B20 lỗi thời |
| G4-1/2 | Phiếu thu / chi tiền mặt + import Excel | Một phần | CRUD có test; import thu có 4 TODO(import) chưa chốt + 0 test quy tắc import; chi import có 46 test |
| G4-3 | Sổ quỹ & DS thu/chi tiền mặt | Một phần | Đủ tầng; BE không có spec; C40 xoá thiếu audit log |
| G4-7 | Sổ tiền gửi NH & bảng kê số dư NH | Một phần | Đủ tầng + PDF; chỉ 3 test BE, 0 test FE |

---

### G4-8 Tiền gửi có kỳ hạn end-to-end (Chi gửi kỳ hạn -> sổ -> Thu lãi/tất toán -> TK ngầm định) — Một phần

**Phạm vi code:**
- proto: `acc-proto/src/app/acc/term_deposit_settlement/**`, `term-deposit-ledger/**`, `bank-payment/**` (field `termDeposit`).
- service: `SVC/domains/bank-payment/term-deposit.ts`, `SVC/domains/term-deposit-settlement/` (service/mutate/write/settlement-interest/settlement-lines), `SVC/domains/term-deposit-ledger/term-deposit-ledger.service.ts`, `SVC/domains/slip-common/cash-bank-profile.ts:153-222,437-438`, repo `SVC/infrastructure/postgresql/repositories/{term-deposit-settlement,cash-bank-slip,bank-cash-ledger}.repository.ts`, migration `SVC/infrastructure/postgresql/migrations/{1791400000000-TermDepositSettlement,1791500000000-OpeningTermDepositDetail,1791600000000-TermDepositReasonSeed}.ts`.
- BFF: `BFF/presentations/term-deposit-settlement/`, `BFF/presentations/term-deposit-ledger/`.
- FE: `FE/features/accounting/{bank-payment/TermDepositPanel.tsx,term-deposit-settlement/,term-deposit-ledger/,bank-deposit-ledger-list/index.tsx,opening-balance/OpeningBalanceTermDepositTab.tsx}`.
- spec: `.../deposit-module/{chi-tien-gui-ky-han,thu-tien-gui-lai-suat,tk-ngam-dinh-tien-gui-ky-han}/spec.v2.md` (+ `spec.md` bản gốc), `Bảng kê số dư tiền gửi có kỳ hạn/`, `Số dư đầu kỳ - Chi tiết .../`, `thu-tien-gui-lai-suat/tat-toan-so-dau-ky/`; SDD ledger `acc-spec-kit/.superpowers/sdd/plan-thu-tien-gui-lai-suat/progress.md`.

**1. Mục đích nghiệp vụ.** Quản lý vòng đời một sổ tiền gửi có kỳ hạn (TK 1281/1288): (a) Chi tiền gửi lý do 17 "Gửi tiền có kỳ hạn" sinh sổ, (b) Sổ tiền gửi/bảng kê theo dõi số dư, (c) Thu tiền gửi lãi suất tất toán một hoặc nhiều sổ (đúng hạn hoặc rút trước hạn) và tự sinh dòng gốc + lãi, (d) TK ngầm định theo journal 80410 (gửi) / 80420 (thu hồi).

**2. Yêu cầu nghiệp vụ.** Nguồn spec v2 (bản v2 2026-11-11 sửa bản gốc: 80370->80410, 80380->80420): chi-tien-gui-ky-han FR-001..FR-015 (lý do 17, tab "Sổ tiền gửi", ngày đáo hạn cộng tháng/ngày, chặn sửa/xoá khi đã tất toán FR-011); thu-tien-gui-lai-suat FR-001..FR-021 (dialog "Chọn phiếu gửi tiền" FR-003/004, lãi dự tính FR-006: đáo hạn = gốc×lãi suất×ngày(gửi->đáo hạn)/cơ sở; trước hạn = gốc×lãi suất rút trước hạn×ngày(gửi->tất toán)/cơ sở). Không có menu riêng, vào từ dropdown "Thu tiền gửi" ở Danh sách thu-chi tiền gửi (spec.v2.md dòng 24-33). **Lệch spec được ghi nhận trong v2 và chờ PO xác nhận:** chưa có lọc Ngân hàng + cột "Số sổ đã tất toán" (FR-021); nút dialog ghi "Xác nhận" thay vì "Đồng ý".

**3. Luồng người dùng.** Danh sách thu-chi tiền gửi -> Thêm phiếu chi với `?termDeposit=1` (`bank-deposit-ledger-list/index.tsx:51-74`) mở B40 chọn sẵn lý do 17, tab Sổ tiền gửi -> Lưu sinh sổ. Dropdown "Thu tiền gửi" -> "Thu tiền gửi lãi suất" -> `TermDepositSettlementWorkspace` (index.tsx:150-153, màn ảo B10T) tự mở `DepositPickerDialog` -> tick sổ -> build dòng hạch toán -> sửa "Lãi thực nhận" -> Lưu. Báo cáo "Sổ tiền gửi có kỳ hạn/bảng kê" ở route `/accounting/term-deposit-ledger` (`menuItems.tsx:466`).

**4. Frontend.** Chi: `bank-payment/TermDepositPanel.tsx` + `termDeposit.ts` (test `__tests__/termDeposit.test.ts`). Thu: hook `useTermDepositSettlementEditor.ts` (tái tính khi đổi ngày: `changeDates`; giữ lãi sửa tay), `settlement.rules.ts`, `settlementEditor.rules.ts` (vd `narrationAfterRemove`), các grid/dialog. Sổ: `term-deposit-ledger/*` (`useSummaryReport.ts`, `output.ts`). Test FE chỉ cho phần rule (3 file: settlement.rules.test.ts, settlementEditor.rules.test.ts, output.test.ts) + `BankReceiptWorkspace.settlement.test.tsx`; không có test hook/UI.

**5. Backend.** Chi: `prepareTermDeposit()` (term-deposit.ts:35-121) kiểm tra số sổ <=50 ký tự, VND, kỳ hạn nguyên >0, lãi suất `^\d{1,8}(\.\d{1,2})?$` >0, cơ sở 365/360, TK lãi bắt đầu '515', TK gốc bắt đầu '128' và đối ứng '112'; ngày đáo hạn cộng tháng có kẹp cuối tháng (dòng 88-96); lãi dự tính làm tròn `toFixed(0)` (ROUND_HALF_UP). Lưu qua `bank-payment.service.ts:764-789,1360-1398`; upsert `AC_TERM_DEPOSIT_T` ở `cash-bank-slip.repository.ts:287-304` (trùng số sổ -> `TERM_DEPOSIT_DUPLICATE`). Thu: `settlement-interest.ts:47-71` — nếu `settleDate >= maturityDate` dùng `interestRate` và ngày gửi->đáo hạn, ngược lại dùng `earlyRate || '0'` (không có lãi rút trước hạn thì lãi = 0) và ngày gửi->tất toán; làm tròn theo `roundType` (0 floor / 1 ceil / còn lại half-up; tham số env 10630). `settlement-lines.ts` sinh dòng gốc + lãi; `term-deposit-settlement.mutate.ts` (869 dòng) / `.write.ts` (797 dòng) tạo/sửa/xoá/nhân bản; sửa = xoá và tạo lại (đổi `membSlipNo`, giữ số chứng từ, theo progress.md); khoá `FOR UPDATE` header ở `mutate.ts:131-136` (sau final review I1) và yêu cầu holder === chính phiếu (mutate.ts:592/649, write.ts:268/271).

**6. API.** BFF `accounting/term-deposit-settlements` (`BFF/.../term-deposit-settlement.controller.ts`): GET `defaults`->`GetTermDepositSettlementDefaults`, GET `next-voucher-no`->`NextVoucherNo`, POST `open-deposits`->`ListOpenDeposits`, POST `build`->`BuildSettlement`, GET `:membSlipNo`->`GetTermDepositSettlement`, GET `:membSlipNo/copy`->`CopyTermDepositSettlement`, POST/PUT->`SaveTermDepositSettlement` (có `force` + `warnings` FIRMBANK/CMS như B20), DELETE (body JSON `{membSlipNos,force,preview}`)->`DeleteTermDepositSettlements`; 8 RPC khớp 8 `@GrpcMethod` trong `term-deposit-settlement.controller.ts:29-78`. Sổ: GET `accounting/term-deposit-ledger` (1 route) -> `term-deposit-ledger.service.search`. Chi tiền gửi dùng route bank-payment hiện có.

**7. Bảng DB.** `AC_TERM_DEPOSIT_T` (khoá `memb_busnpers_no, corp_code, memb_slip_no`, cột `deposit_no, settlement_slip_no, bank_cd, term, term_unit, interest_rate, interest_basis, early_rate, interest_account, start_date, maturity_date, principal, expected_interest, principal_account, source_account` + 4 cột snapshot `settlement_rate, settlement_early_days, settlement_expected_interest, settlement_actual_interest`; unique index `uq_ac_term_deposit_no`, migration 1791400000000). `AC_TERM_DEPOSIT_STL_LINE_T` (liên kết dòng AC_GNR_SLIP_T.LINE_NO -> sổ, `line_kind` PRINCIPAL/INTEREST, không FK có chủ đích). `AC_OPN_ACC_TERM_DEPOSIT_DETAIL_T` (số dư đầu kỳ, migration 1791500000000, join qua `AC_FINSTMT_ACC_AMT_T`; tất toán sổ đầu kỳ qua `findDeposits ... FOR UPDATE OF o`, repo:308). Phiếu: `AC_CSBK_H_T` (SLIP_TYPE='B10', IN_OUT_CD='17'), `AC_GNR_SLIP_T`. TK ngầm định: `AC_REL_STND_T` (SEQ 17: 80410 TYPE '2'/'2', 80420 '2'/'1', migration 1791600000000-TermDepositReasonSeed.ts:27-28) và `AC_STND_JNLY_T` (seed 80410/80420 theo từng tenant trong 1791400000000 dòng 4, chỉ sao khi chưa có).

**8. Phân quyền.** Không thêm phân quyền riêng; dựa vào cơ chế chung của bank-receipt/bank-payment [Giả định: không mở phần guard để xác minh].

**9. Quyết định kỹ thuật.** (a) Phiếu tất toán lưu như B10 + IN_OUT_CD '17', màn ảo B10T; mọi nơi phải đi qua `isTermDepositSettlement` (cash-bank-profile.ts:191), `settlementSlipPredicate(alias)` (:207, kiểm tra alias bằng regex chống SQL injection), `screenSlipType` (:215), hằng `TERM_DEPOSIT_SETTLEMENT_SLIP_TYPE='B10'` (:169), journal `TERM_DEPOSIT_SETTLEMENT_JOURNAL='80420'` (:165), gửi `TERM_DEPOSIT_JOURNAL='80410'` (:438). Ledger cũng gọi helper (`bank-cash-ledger.repository.ts:207`, `bank-cash-ledger.service.ts:104`). **Lưu ý:** `term-deposit-ledger.service.ts:168` hard-code `'B10T'` trong SQL thay vì dùng hằng. (b) `settlement_slip_no` **chỉ đọc từ phía phiếu chi**: INSERT/UPSERT (cash-bank-slip.repository.ts:287-304) không bao giờ ghi cột này; chỉ `attach/detach` trong `term-deposit-settlement.repository.ts:327-410` đặt/xoá (attach có điều kiện `settlement_slip_no IS NULL` -> chống tất toán đôi), và phiếu chi bị chặn sửa/xoá bằng `TERM_DEPOSIT_SETTLED` (bank-payment.service.ts:1562). (c) `ledger` lấy lãi và gốc theo `link.line_kind` (term-deposit-ledger.service.ts:175-177).

**10. Lỗi & edge case.** Mã chi: `TERM_DEPOSIT_{DEPOSIT_NO,BANK,CURRENCY,TERM,TERM_UNIT,INTEREST_RATE,INTEREST_BASIS,EARLY_RATE,INTEREST_ACCOUNT,NOTE,ACCOUNTS,PRINCIPAL,MATURITY_DATE,DUPLICATE,SETTLED}`. Mã thu: `TERM_DEPOSIT_{ALREADY_SETTLED,NOT_FOUND,SETTLEMENT_REQUIRED,SETTLE_BEFORE_START,ACTUAL_INTEREST,PRINCIPAL_LINE_REQUIRED,DATE_CHANGES_INTEREST}`. Cảnh báo `FIRMBANK_REFERENCED`/CMS cho Sửa/Xoá phiếu thu tất toán qua `force`.

**11. Test.** Số `it/test` đếm theo regex: settlement-interest.spec 11, settlement-lines.spec 6, `__tests__/{read 18, save-create 18, save-update 29, delete 11}`, term-deposit.spec (chi) 3, term-deposit-ledger.postgres.spec 10, BFF controller spec 19; FE chỉ test rule. Progress.md ghi: jest settlement 85/85, acc-fe vitest 98/98, acc-bff 198/198; acc-service có 8 suite/17 test fail ở baseline develop (không do tính năng). KHÔNG test: reprice hook FE, migration 1791400000000 trên schema thật nhiều tenant (chỉ test mock, `__tests__/*.spec.ts` trong migrations), điều kiện đua xoá-tạo ledger (N3 deadlock tiềm ẩn).

**12. Thách thức & đề xuất.**
- **Hai dạng bảng `AC_TERM_DEPOSIT_T`:** `acc-service/scripts/saas_template_acc.sql` KHÔNG có bảng này (grep rỗng), tức template không định nghĩa; migration 1791400000000 (:100-160) xử lý 3 trường hợp: thiếu -> tạo dạng cột; dạng cột -> giữ; dạng cũ `deposit jsonb` -> DROP + tạo lại nếu rỗng, bỏ qua kèm cảnh báo nếu có dữ liệu. Ledger progress.md ghi 88 schema dev ở dạng jsonb cũ, chỉ `acc_sambu` ở dạng cột, và sự kiện "I3 parked release blocker" — nhưng migration hiện tại đã xử lý trường hợp rỗng, nên ghi chú cũ có thể lỗi thời [Giả định]. Đề xuất: đưa DDL dạng cột vào template + chạy test migration trên bản sao DB.
- **Migration đang bị gỡ khỏi MR:** progress.md ghi commit `8e437af` gỡ `1791400000000` + spec; file vẫn có trong cây hiện tại nhưng cần xác nhận đã lên develop; runtime cần 4 cột + `AC_TERM_DEPOSIT_STL_LINE_T` + seed 80410/80420, nếu không lên thì lỗi SQL. Ledger ghi seed còn đổ cả partition `0000000000/0000` trong schema tenant (chưa quyết).
- Lãi suất rút trước hạn rỗng -> lãi dự tính 0 mà không cảnh báo (settlement-interest.ts:61) — nên bắt buộc hoặc cảnh báo FE.
- Hằng 'B10T' hard-code trong SQL ledger; `prepareTermDeposit` và `settlement-interest.ts` đều tự khai báo `Decimal.clone` (trùng).
- Minor đã ghi nhận chưa sửa: form vẫn ở chế độ Sửa sau khi đổi ngày và lưu; Đối tác không re-default khi bỏ sổ đầu; ILIKE không escape `%`/`_`.
- `[NEEDS CLARIFICATION]` độ dài số sổ còn mở trong spec chi (Validation Rules); code dùng 50.

---

### G4-4 Chi tiền gửi (bank-payment, legacy ACBK10250000, SLIP_TYPE B40) — Một phần

**Phạm vi code:**
- proto: `acc-proto/src/app/acc/bank_payment/**` (service `BankPaymentService`) [đường dẫn proto chính xác không mở được — `find -ipath '*bank-payment*'` không trả file; xem `acc-bff/src/domains/bank-payment/bank-payment.grpc.setup.ts`].
- service: `SVC/domains/bank-payment/{bank-payment.controller,service(1806 dòng),mappers,profile,module,term-deposit}.ts` + `slip-common/{cash-bank-profile.ts:484 BANK_PAYMENT_PROFILE, fx-journal.ts, fx-period-guard.ts, bank-balance.ts, slip-tax.ts, slip-tax-validation.ts}`.
- BFF: `BFF/presentations/bank-payment/bank-payment.controller.ts`, `BFF/domains/bank-payment/bank-payment.usecase.ts`.
- FE: `FE/features/accounting/bank-payment/` (BankPaymentWorkspace, HeaderSection, Toolbar, TaxGrid, bankPayment.rules.ts, bankPaymentValidationRules.ts, deleteBankPayments.ts, useBankPaymentDefaults.ts), API `FE/services/api/bankPayments.ts:459` (`${GATEWAY.accounting}/bank-payments`).
- spec/docs: `acc-spec-kit/specs/003-sprint3/tien-gui/chi-tien-gui/spec.md` (US1-US5), `docs/Chi tien gui/implementation-plan.md` (Task 0-21, quyết định D1-D12), `docs/Chi tien gui/Task/Task02..20_*_Summary.md`, phân tích legacy `infoplus_accounting/my-documents/chitiengui_bankpayment/*` (nhiều Note R25/R36/R37, MSG_6610, MSG_80040).

**1. Mục đích.** Lập phiếu chi tiền gửi (chi qua tài khoản ngân hàng): trả nợ vay, tạm ứng, chi khác, trả lại tiền hàng (kèm tab thuế GTGT đầu vào), chi gửi tiền kỳ hạn (lý do 17, xem G4-8).

**2. Yêu cầu.** Nguyên tắc ba tầng trong plan: đã làm rõ -> làm theo; chưa rõ -> migrate y legacy; lỗi đã xác định S1-S20 -> không copy. Các quyết định chính: D1 tỷ giá ghi sổ tính trực tiếp từ `AC_GNR_SLIP_T` (Postgres không có trigger như SQL Server); D3 kiểm tra âm quỹ lũy kế từ 01/01 đến `WRITE_DT` nhưng thông báo MSG_80040 in `SLIP_DT`; D4 tab thuế hiện khi `IN_OUT_CD ∈ {7,8,9}`; D5 đổi ngày khi sửa = đánh số lại + xoá/tạo trong cùng 1 giao dịch; D7 cặp chênh lệch tỷ giá `0020/0021` xoá và tính lại theo `MEMB_SLIP_NO+LINE_NO`; D10 chỉ cảnh báo FirmBank (MSG_6610 -> `force=true`), nhưng xoá cascade thêm `CMS_REFERENCE_CSBK` (sửa smell S7). Chế độ kế toán: TT200/133/99 có UI, TT88 chỉ ở mức profile (D8, không có layout UI TT88).

**3. Luồng người dùng.** Không có route riêng trong `routes/accounting/index.tsx`; workspace mở từ trang Danh sách thu-chi tiền gửi (`bank-deposit-ledger-list/index.tsx`, cũng được `cash-ledger/index.tsx` và `cash-payment/.../CashPaymentHeaderForm.tsx` tham chiếu). Chọn PTTT (`TRS_TP` 1/2/3) -> lý do -> lưới hạch toán (TAB1) + tab thuế (TAB2) -> Lưu; cảnh báo xác nhận (thuế lệch, âm quỹ) -> `force`.

**4. Frontend.** `bankPayment.rules.ts` + `bankPaymentValidationRules.ts` có vitest (`__tests__/bankPayment.rules.test.ts`, `bankPaymentValidationRules.test.ts`, `termDeposit.test.ts`). Có 3 TODO FE: `BankPaymentWorkspace.tsx:65` (đưa helper dùng chung lên `shared/`), `:511`/`:517` (`TODO(partner-bank-data-quality)` fallback dữ liệu NH đối tác), `TaxGrid.tsx:284` (`BIL_CD`, `CLSF_NO` còn là text thường) — không chặn đường chính.

**5. Backend.** `save()` (service:598-): `validateAndPrepare` kiểm TRS_TP trước (thứ tự legacy), `acctTypeCd` theo kỳ `AC_PRDNO_T`; `collectWarnings` (:906-945) gom cảnh báo trước khi ghi: `checkTaxBalance` rồi `assertBankBalance` (env 11360: `'0'` throw cứng, `'2'` xác nhận); tạo/sửa trong 1 giao dịch; FX ở :1301 chỉ chạy khi `envFlags.fxCalcMode === '1'`; thuế `replaceTax` (:1358) / `deleteTax` (:1590); guard sửa/xoá (:1514-1566): book-lock, `hasFirmBankTransfer` -> cảnh báo `FIRMBANK_REFERENCED`, phiếu gửi kỳ hạn đã tất toán -> `TERM_DEPOSIT_SETTLED`. Xoá lô: một phiếu bị chặn không làm abort cả lô (:1412 `[AMP] §4.11`).

**6. API.** BFF `accounting/bank-payments`: GET `` (list)->`GetListBankPayments`; GET `defaults`->`GetBankPaymentDefaults`; GET `next-voucher-no`->`NextVoucherNo`; GET `:membSlipNo`->`GetBankPayment`; GET `:membSlipNo/copy`->`CopyBankPayment`; POST và PUT `:membSlipNo`->`SaveBankPayment`; DELETE->`DeleteBankPayments`. Đủ 7 `@GrpcMethod` trong `bank-payment.controller.ts:30-70`.

**7. Bảng DB.** `AC_CSBK_H_T` (header, SLIP_TYPE B40), `AC_GNR_SLIP_T` (dòng hạch toán + FX `0020/0021`), `AC_BANH_T`, `AC_TAX_H_T` (+ dòng thuế), `CMS_REFERENCE_CSBK` (xoá cascade), `AC_TERM_DEPOSIT_T` (lý do 17), `AC_PRDNO_T`, `AC_REL_STND_T`/`AC_STND_JNLY_T` (lý do, journal 80210-80390, 80410).

**8. Phân quyền.** Dùng cơ chế chung (UserContext/tenant); [Giả định] không có kiểm tra quyền chức năng riêng cho B40.

**9. Quyết định kỹ thuật.** Đánh số `SLIP_NO = lpad(MAX+1,5)` dưới `pg_advisory_xact_lock`, voucher category 103 (`CTG/22/`); `A04` dòng nợ = `DEB_ACCT_CD` đọc từ profile (`cash-bank-profile.ts:497 debitA04`); ép `EXCH_RT=1` cho VND ở cả 2 nhánh (S11). Lưu ý comment profile: "relStndType1 '2' — Inferred, not independently verified against AC_REL_STND_T seed data" (`cash-bank-profile.ts:490-493`).

**10. Lỗi/edge.** `SLIP_HEADER_REQUIRED`, `TRS_TP_REQUIRED`, `TERM_DEPOSIT_*`, `TERM_DEPOSIT_SETTLED`, `FIRMBANK_REFERENCED`, MSG_80040 (âm quỹ), MSG_6610 (FirmBank), khoá sổ kỳ (`assertNotLocked`).

**11. Test.** `bank-payment.service.spec.ts` (1682 dòng, 89 `it/test` theo regex), `term-deposit.spec.ts` (3), slip-common: `bank-balance.spec.ts`, `fx-journal.spec.ts`, `fx-period-guard.spec.ts`, `slip-tax.spec.ts`; FE vitest 3 file. Plan Task 21 (E2E, so khớp song song với legacy, hồi quy S4/S10, checks (F)/(G) gating go-live cho D1) — trong `docs/Chi tien gui/Task/` không có Summary cho Task 14, 16, 21; `test-cases.md` có ở `acc-spec-kit/specs/003-sprint3/tien-gui/chi-tien-gui/` nhưng kết quả chạy chưa thấy [Chưa xác minh].

**12. Thách thức & đề xuất.** (a) Plan ghi file `fx-revaluation.ts`, code thực tế là `slip-common/fx-journal.ts` — tài liệu lệch tên. (b) Điều tra chênh lệch tỷ giá (`docs/Chi tien gui/2026-09-07-dieu-tra-chenh-lech-ty-gia.md`) cho thấy D1 phụ thuộc kiểm tra (F) đối soát bảng tổng hợp — chưa có bằng chứng đã đóng. (c) Chi phí CMS fee, tích hợp Habiro, API trạng thái MST (MSG_80041), in ấn nằm ngoài phạm vi (D10) -> parity legacy không đầy đủ. (d) Service 1806 dòng, nên tách thêm theo mảng (tax, fx, term-deposit).

---

### G4-6 Danh sách thu/chi tiền gửi (bank-cash-ledger; FE bank-deposit-ledger-list) — Một phần

**Phạm vi code:**
- proto: service `BankCashLedgerService` (`GetBankCashLedger`, `GetBankCashLedgerLines`, `DeleteBankCashLedgerSlips`, `CheckBankCashLedger`) [proto path chưa mở].
- service: `SVC/domains/bank-cash-ledger/{controller(46),service(616),module,service.spec(250)}.ts`, repo `SVC/infrastructure/postgresql/repositories/bank-cash-ledger.repository.ts` (584 dòng).
- BFF: `BFF/presentations/bank-cash-ledger/bank-cash-ledger.controller.ts` (95 dòng).
- FE: `FE/features/accounting/bank-deposit-ledger-list/{index,SearchSection,TableSection(806),bankDepositLedger.rules,constants,store,types}.ts*`, API `FE/services/api/bankCashLedger.ts`.
- spec: `docs/Danh sach thu chi tien gui/danh-sach-thu-chi-tien-gui/{spec,plan,tasks,test-cases,data-model}.md` (+ bản copy trong `acc-spec-kit/specs/004-sprint4/tien-gui/danh-sach-thu-chi-tien-gui/`).

**1. Mục đích.** Màn tổng hợp mọi chứng từ thu/chi tiền gửi (B10, B20, B10T ảo, B40, B50, các P30/P50...) để tìm, mở, thêm nhanh, nhân bản và xoá hàng loạt chứng từ theo đúng màn đã lập.

**2. Yêu cầu.** Spec FR-014/015 (Sửa/mở: kiểm khoá sổ, Thu tiền gửi đã đồng bộ CMS thì chặn), FR-018..FR-022 (xoá lô: kiểm từng dòng, hiện danh sách dòng lỗi + lý do, cho tiếp tục xoá dòng hợp lệ hoặc huỷ; xoá bằng đúng logic màn gốc FR-020; GenCRM FR-021; tô màu dòng không xoá được FR-022). Legacy: `ACRP53100000`.

**3. Luồng người dùng.** Hai nút dropdown: "Thu tiền" = `RECEIPT_INSERT_SLIP_TYPES ['B10','B20','B10T']`; "Chi tiền" = `PAYMENT_INSERT_SLIP_TYPES ['B40','B50']` (`constants.ts:58-59`; `TableSection.tsx:642-684`). Mục B10T mở `TermDepositSettlementWorkspace` (`index.tsx:149-153`). Nhấp số chứng từ/Sửa -> `dispatchOpen` mở màn gốc theo `resolveLedgerAction` (loại không hỗ trợ -> `message.info(openSlipUnsupported)`).

**4. Frontend.** Xoá lô: `previewDelete -> deleteBankCashLedgerSlips(nos,false,true)` -> `DeleteCheckModal` -> xoá các dòng hợp lệ + cảnh báo đã tick với `force=true`; dòng bị chặn giữ tick và tô đỏ (`TableSection.tsx:228-262`, class `bank-deposit-ledger-row--blocked:762`). Mỗi màn gốc có helper xoá riêng với retry `force`: `bank-payment/deleteBankPayments.ts:10` chỉ có `FIRMBANK_REFERENCED` (comment: B40 không có CMS guard), `bank-receipt/deleteBankReceipts.ts`, `bank-customer-receipt/deleteBankCustomerReceipts.ts`, `sales-customer-receipt/deleteSalesCustomerReceipts.ts` có `CMS_SYNCED` (grep 4 file FE + i18n en/ko/vi).

**5. Backend.** `deleteBankCashLedgerSlips` (service:453-538) là dispatcher: tra `findIdentities`; không tìm thấy -> `NOT_FOUND`; type ngoài `SUPPORTED_SLIP_TYPES = B10, B10T, B20, B40, B50, C10, S70` -> `SLIP_TYPE_NOT_SUPPORTED` (blocked); gom theo type rồi gọi `delete()` của service sở hữu (`serviceFor`: B10 bankReceipt, B10T termDepositSettlement, B20 bankCustomerReceipt, B40 bankPayment, B50 bankVendorPayment, C10 cashReceipt, S70 salesCustomerReceipt); `preview=true` chạy hết guard không ghi, rồi bổ sung `voucherno` từ ledger. `FIRMBANK_REFERENCED`/`CMS_SYNCED` do từng service (vd `hasFirmBankTransfer` ở bank-payment.service.ts:1553; CMS ở bank-customer-receipt.mutate.ts) phát sinh dưới dạng RpcException `FAILED_PRECONDITION` + code, dispatcher để nó đi thẳng ra FE (khối `catch` ở :512-518 chỉ `throw e` ở cả hai nhánh — dead branch).

**6. API.** `accounting/bank-cash-ledger`: GET `` -> `GetBankCashLedger`; POST `delete` -> `DeleteBankCashLedgerSlips`; POST `check` -> `CheckBankCashLedger`; GET `:membSlipNo/lines` -> `GetBankCashLedgerLines` (`bank-cash-ledger.controller.ts` BFF :31,47,64,81 ↔ service controller :19-40).

**7. Bảng DB.** Đọc: `AC_CSBK_H_T`, `AC_GNR_SLIP_T`/`AC_BANH_T`, `AC_TERM_DEPOSIT_T`, `AC_REL_STND_T` (điều kiện `B40 + 80410 + TYPE1='2'`, repo:166), `SY_0076` (tên loại phiếu). Xoá: do từng service.

**8. Phân quyền.** Chung (tenant/user context); [Giả định] không có guard riêng.

**9. Quyết định kỹ thuật.** Màn ảo B10T qua `settlementSlipPredicate('c')` (repo:207) để list trả `B10T` và xoá đi đúng service; tên loại phiếu B10T lấy theo B10 (`slipTypeName`, service:103).

**10. Lỗi.** `NOT_FOUND`, `SLIP_TYPE_NOT_SUPPORTED`, `FIRMBANK_REFERENCED`, `CMS_SYNCED`, kèm `blockedSlipNos`.

**11. Test.** BE `bank-cash-ledger.service.spec.ts` 8 test; FE `bankDepositLedger.rules.test.ts` 13 test. Không có test cho `deleteBankCashLedgerSlips` dispatcher qua nhiều loại [suy ra từ số test, chưa đọc nội dung]. `docs/Danh sach thu chi tien gui/danh-sach-thu-chi-tien-gui/tasks.md` còn 29 dòng `- [ ]`, 0 dòng `- [x]` — file task không được cập nhật, không phản ánh tiến độ thật.

**12. Thách thức/đề xuất.**
- **Phát hiện:** `?termDeposit=1` (mở B40 chọn sẵn lý do 17, `index.tsx:51-74`, `BankPaymentWorkspace.tsx:399-410`) **không có nơi nào trong FE sinh ra tham số này** (grep toàn `acc-fe/src`: chỉ nơi đọc). Menu "Chi tiền" chỉ có B40, B50, nên lối tắt "Chi tiền gửi kỳ hạn" của spec chi-tien-gui-ky-han FR-014 có vẻ chưa có nút kích hoạt (chỉ vào được qua URL hoặc chọn lý do 17 thủ công) [suy ra từ grep].
- RPC `CheckBankCashLedger` (BFF `POST check`) có client `checkBankCashLedger` (`services/api/bankCashLedger.ts:183`) nhưng không thấy component nào gọi ngoài lớp services (grep) — kiểm tra trước khi Sửa của FR-015 (CMS đã đồng bộ) chưa được nối; comment `TableSection.tsx:271-274` còn nói "there is no backend RPC to preview a guard".
- Spec v2 thu-tien-gui-lai-suat: chưa có lọc theo Ngân hàng và cột "Số sổ đã tất toán" trên danh sách (PO cần xác nhận). `SUPPORTED_SLIP_TYPES` không gồm `P30/P50/B60`-loại hiển thị trong list -> xoá các loại này bị chặn `SLIP_TYPE_NOT_SUPPORTED` [FE type `BankDepositSlipType` có B60].

---

### G4-5 Thu tiền gửi (B10), Thu tiền hàng tiền gửi / KH qua NH (B20), Trả tiền hàng tiền gửi / NCC qua NH (B50), Thu tiền hàng (S70) — Một phần (B10, B20 đủ; B50, S70 thiếu test service)

**Phạm vi code (mỗi loại):**
- B10 bank-receipt: `SVC/domains/bank-receipt/` (service 1285 dòng), BFF `accounting/bank-receipts`, FE `features/accounting/bank-receipt/`; spec `acc-spec-kit/specs/003-sprint3/tien-gui/thu-tien-gui`.
- B20 bank-customer-receipt: `SVC/domains/bank-customer-receipt/` (service 1054 + mutate 924), BFF `accounting/bank-customer-receipts`, FE `bank-customer-receipt/`; spec `004-sprint4/tien-gui/thu-tien-hang-tien-gui`.
- B50 bank-vendor-payment (legacy ACBK10300000): `SVC/domains/bank-vendor-payment/` (service 1669 + write + `payable-settlement.ts`), BFF `accounting/bank-vendor-payments`, FE `bank-vendor-payment/`; spec `003/004-sprint*/tien-gui/tra-tien-hang-tien-gui`.
- S70 sales-customer-receipt (ACSA10300000, menu TDSA10300000): `SVC/domains/sales-customer-receipt/` (service 1192 + mutate 974), BFF `accounting/sales-customer-receipts`, FE `sales-customer-receipt/`; spec `005-sprint5/ban-hang/thu-tien-hang`.
- Khuôn dùng chung: `SVC/domains/slip-common/cash-bank-profile.ts` (`CashBankSlipProfile` + `BANK_RECEIPT_PROFILE` :99, B20 :149, B10T :175, `BANK_PAYMENT_PROFILE` :484, B50 :561), `slip-common/{fx-*, bank-balance, journal-lines, voucher-number, book-lock}`, repo `cash-bank-slip.repository.ts`.

**1. Mục đích.** Bốn loại chứng từ thu/chi qua tài khoản ngân hàng: B10 thu khác (nhiều lý do, gồm lý do 17 tất toán -> B10T), B20 thu tiền hàng của KH có đối trừ công nợ phải thu, B50 trả NCC có đối trừ công nợ phải trả, S70 là B20 đặt ở phân hệ Bán hàng nhưng dùng cho cả tiền mặt và ngân hàng.

**2. Yêu cầu.** Spec riêng từng màn (US/FR trong các thư mục trên); parity legacy ACBK10100000 (B10), ACBK10150000 (B20), ACBK10300000 (B50), ACSA10300000 (S70). Spec B50 chưa mở nội dung (chỉ xác định thư mục) [Chưa xác minh chi tiết FR].

**3. Luồng người dùng.** Các màn B10/B20/B40/B50 mở từ Danh sách thu-chi tiền gửi (G4-6); S70 từ menu Bán hàng. B20/S70: mở dialog "công nợ phải thu" (`POST open-receivables`) -> xem trước phân bổ (`POST build-allocation`) -> Lưu. B50: `GET open-payables` -> `POST build-settlement` -> Lưu.

**4. Frontend.** Mỗi màn có workspace/hook riêng; helper xoá có retry `force` khi gặp `FIRMBANK_REFERENCED`/`CMS_SYNCED` (B10, B20, S70; B40 chỉ FirmBank). Test FE: bank-receipt 5 file, bank-customer-receipt 5, bank-vendor-payment 2 (`bankVendorPaymentSaveIssues.test.ts`, `lineRebuild.test.ts`), sales-customer-receipt 1. Không thấy TODO FE trong 4 thư mục.

**5. Backend.** Kiến trúc chung: profile (`CashBankSlipProfile`: `slipType`, `csBkTp`, `voucherCategory`, `functionCode`, `jnlyTps()`, `relStndType2()`) tham số hoá để dùng chung các khối ghi header/lines/FX/thuế. Điểm khác biệt chính:

| | B10 | B20 | B50 | S70 |
|---|---|---|---|---|
| Hướng/voucherCategory | thu, 102 | thu (spread từ B10, :149) | chi, 103 (:561-565) | như B20 nhưng theo `TRS_TP` |
| Đối trừ công nợ | không | AR (`open-receivables`, `build-allocation`, `effective-rate`) | AP (`open-payables`, `build-settlement`, `payable-settlement.ts`), 3 chế độ save NEW/EDIT/QEDIT (service:165) | AR như B20 (+ `POST print`) |
| Lý do | nhiều, gồm 17 (B10T) | cố định | cố định | cố định |
| Tiền | theo phiếu | theo phiếu | theo phiếu, env 11311 gộp dòng 1 hay nhiều NCC (service:504,681) | `TRS_TP` '4' ngân hàng / '5' tiền mặt, `CS_BK_TP` suy từ TRS_TP (`sales-customer-receipt.profile.ts:12-42,88`) |
| Khoá màn | — | — | — | env 11060='0' từ chối mọi call (chỉ TT200/133/99, service:130-133,822) |
| Cảnh báo sửa/xoá | FIRMBANK + CMS (service:1166-1169) | FIRMBANK + CMS (mutate:168-171) | [chưa kiểm tra] | FIRMBANK + CMS (mutate:169-172) |

B20 và S70 là bản sao cấu trúc (comment `sales-customer-receipt.service.ts` "close structural mirror of B20") — nhân đôi ~2000 dòng logic mutate/write.

**6. API.** B10: `accounting/bank-receipts` (8 route, 8 RPC trong controller service). B20: 10 route (`+ effective-rate, open-receivables, build-allocation`), 11 `@GrpcMethod`. B50: 9 route (`+ open-payables, build-settlement`), 10 RPC. S70: 11 route (`+ print`), 11 RPC. Toàn bộ tên route khớp một RPC tương ứng ở mức đếm; chưa đối chiếu từng tên.

**7. Bảng DB.** `AC_CSBK_H_T`, `AC_GNR_SLIP_T`, `AC_BANH_T`; công nợ: bảng bộ đếm AR/AP (đối trừ, `debtOffsetRepo`, "AR counters put back" khi xoá B20); xoá cascade `CMS_REFERENCE_CSBK`. Chi tiết bảng công nợ chưa liệt kê [Chưa xác minh].

**8. Phân quyền.** Chung; S70 có khoá màn theo tham số hệ thống 11060.

**9. Quyết định.** Tham số hoá profile thay vì copy (plan chi tiền gửi Task 3); `validateAndPrepare` dùng chung giữa create/update. Tất toán sổ kỳ hạn dùng cùng khuôn B10 + `IN_OUT_CD '17'` (G4-8).

**10. Lỗi.** Mã `rejectSlip` theo từng service (bucket SLIP + COMMON); cảnh báo xác nhận `FIRMBANK_REFERENCED`, `CMS_SYNCED`; kiểm tiền tệ mềm MSG_10513/10514 (BUG-276, bank-receipt) trả về dạng warning, `force` để ghi tiếp.

**11. Test.** Số `it/test` (regex): bank-receipt 81 (service.spec + mappers.spec), bank-customer-receipt 92 (`__tests__` read/save-create/save-update/delete/delete-preview/fx-period-guard), **bank-vendor-payment 9 (chỉ `fx-period-guard.spec.ts`; không có spec cho service/write/payable-settlement)**, **sales-customer-receipt 9 (chỉ `delete-preview` + `fx-period-guard`; không có spec cho save/allocation)**.

**12. Thách thức & đề xuất.**
- B50 (1669 dòng service) và S70 (2100+ dòng) gần như không có test service-level — rủi ro cao nhất nhóm; cần test đối trừ công nợ/3 chế độ save của B50 và save/allocation của S70.
- Doc-comment cũ: `bank-customer-receipt.service.ts:145` ghi "`update()` and `delete()` still fail loudly (Task 10)" nhưng `update` gọi `updateSlip` và `delete` gọi `deleteSlips` (service.ts:915-921) — tài liệu lệch code.
- B20/S70 lặp lại cấu trúc; nên rút `mutate/write` chung theo profile.
- B50 chưa kiểm FIRMBANK/CMS ở cột bảng so sánh — cần đọc `bank-vendor-payment.write.ts`.

---

### G4-1 / G4-2 Phiếu thu tiền mặt (cash-receipt, C10) và Phiếu chi tiền mặt (cash-payment, C40) — Một phần

**Phạm vi code:**
- service: `SVC/domains/cash-receipt/` (service 1310 dòng, import.service 640, import.rules 300, import.slip-rules 477, constants 139); `SVC/domains/cash-payment/` (service 1454, import.service 758, import.rules 425, import.slip-rules 598, cash-payment-validation 149); profile `slip-common/cash-bank-profile.ts:267` (C40), `:377` (C10).
- BFF: `BFF/presentations/cash-receipt/`, `cash-payment/`.
- FE: `FE/features/accounting/cash-receipt/` (Workspace, LineGrid, SaleOrderPickerModal, `import/*`), `cash-payment/` (components/hooks/helpers/store, `__tests__`).
- spec: `acc-spec-kit/specs/003-sprint3/tien-mat/{thu-tien-mat,chi-tien-mat}/spec.md`, `004-sprint4/tien-mat/{nhap-excel-thu-tien-mat,nhap-excel-chi-tien-mat}/{spec,validation-rules,legacy-analysis,test-cases}.md`.

**1. Mục đích.** Lập phiếu thu/chi tiền mặt (quỹ tiền mặt) và nhập hàng loạt từ Excel.

**2. Yêu cầu.** Spec 003 (CRUD, nhân bản, xoá) + spec 004 (import: bảng `validation-rules.md`, mã lỗi/cảnh báo theo mã T07/T16/T20/T29). Legacy chi: `ACCH10250000` (functionCode `MOCH10250000`; comment profile lưu ý "AECH" chỉ là menu in).

**3. Luồng người dùng.** Danh sách + workspace (CashReceiptListView/Workspace); thu tiền mặt có chọn đơn bán hàng (`SaleOrderPickerModal`, `viewSaleOrderRoute`, Workspace.tsx:1404) và in phiếu (`POST print`, BFF cash-receipt, template `CASH_RECEIPT_SLIP_A5`); cả hai có nhập Excel: `CashReceiptImportExcel.tsx` -> `POST import-excel/validate` -> `POST import-excel/save`.

**4. Frontend.** Thu: `CashReceiptWorkspace/LineGrid/Toolbar/FooterTotals/CurrencyBar`, `cashReceiptSaveIssues.ts`, import FE (`import/*`: validation, guide sheet, lookup modals). Chi: kiến trúc component/hook (`components/cash-payment-editor`, `hooks`, `helpers`). Test FE: thu 1 file (`cashReceiptImportDecimals.test.ts`) + `__tests__` chung; chi 4 file (`cashPaymentValidationRules`, `importColumnContract`, `importNormalize`, `importValidator`).

**5. Backend.** Cùng khuôn `CashBankSlipProfile`. Khác biệt cấu hình: C10 `csBkTp '1'`, `inOutTp '1'`, `voucherCategory 100`, bank side DEB / partner CRD; C40 `inOutTp '2'`, `voucherCategory 101`, bank side CRD / partner DEB, `debitA04 'NONE'`, `relStndType1 '1'`; `relStndType2` của C10 "NOT verified against real data… kept for interface shape only" (:372-375). Chi có thêm `cash-payment-validation.ts`. Import tách 3 lớp: `*-import.rules.ts` (kiểm từng dòng), `*-import.slip-rules.ts` (kiểm cấp phiếu, sinh số chứng từ), `*-import.service.ts` (validate + lưu); C40 import mỏng hơn thu ở phần quy tắc dùng chung, C10 được mirror từ C40 ("sibling cash-payment import already ported it", rules.ts:178-181).

**6. API.** Cash-receipt BFF: GET ``, GET `defaults`, GET `next-voucher-no`, GET `:membSlipNo`, GET `:membSlipNo/copy`, POST ``, PUT `:membSlipNo`, DELETE ``, POST `import-excel/validate`, POST `import-excel/save`, POST `print` (print đi qua `reportPdfUsecase`, không phải RPC phiếu). Service có 9 RPC: `GetListCashReceipts, GetCashReceipt, SaveCashReceipt, DeleteCashReceipts, GetCashReceiptDefaults, NextVoucherNo, CopyCashReceipt, ValidateCashReceiptImport, ImportCashReceipts`; cash-payment cùng 9 RPC tên tương ứng (`...CashPayment...`), BFF 10 route, **không có route print**.

**7. Bảng DB.** `AC_CSBK_H_T` (SLIP_TYPE C10/C40), `AC_GNR_SLIP_T`, tham số `AC_REL_STND_T`/`AC_STND_JNLY_T` (JNLY_TP riêng cho cash, `cashReceiptJnlyTpMapFor`). Import không có bảng staging riêng [suy ra: không thấy repo import; chưa xác minh].

**8. Phân quyền.** Chung.

**9. Quyết định.** Xác nhận với nguồn legacy ở comment (`CategoryEnum.cs`, `ACCH10250000.cs:331,2437`). Import hai lần kiểm (validate trước, save sau) cùng `slip-rules`.

**10. Lỗi.** Mã trong `cash-receipt-import.constants.ts` (`CASH_RECEIPT_IMPORT_WARNING_CODE`, ví dụ T20: TT133, TK có 711/811/635 thiếu Business No) và `E.SPECIAL_CHARS`, `F.SLIP_NO`.

**11. Test.** Thu: `cash-receipt.service.spec.ts` 59, `cash-receipt.mappers.spec.ts` 10, `cash-receipt-import.fx-guard.spec.ts` 3 — **không có spec cho `cash-receipt-import.rules/slip-rules/service`** (~1400 dòng). Chi: `cash-payment.service.spec.ts` 37, `cash-payment-import.slip-rules.spec.ts` 26, `cash-payment-import.spec.ts` 20, fx-guard 1.

**12. Thách thức & đề xuất.** (a) **TODO(import) chưa chốt:** `cash-receipt-import.constants.ts:127` ("Option B" cảnh báo, §5.3 cần PO sign-off); `cash-receipt-import.rules.ts:180` (T07 ký tự đặc biệt số chứng từ — port cứng từ cash-payment, cần BA xác nhận); `rules.ts:208` (số chứng từ trùng giữa các phiếu); `slip-rules.ts:303` (T29/T16 mapping). Có TODO trên đường chính của import thu -> không thể gọi "hoàn chỉnh". (b) Test import thu thiếu so với chi (0 vs 46 test quy tắc). (c) Print chỉ có ở thu, chi chưa có route in trong BFF [suy ra từ danh sách route]. (d) Hai service ~1300-1450 dòng lặp nhiều logic.

---

### G4-3 Sổ quỹ & danh sách thu/chi tiền mặt (cash-ledger, cash-book) — Một phần

**Trạng thái.** Một phần: hai màn đủ tầng nhưng gần như không có test BE.

**Mục đích.** `cash-ledger`: danh sách thu/chi tiền mặt (hub xem, mở, xoá hàng loạt C10/C40/P30/P50/S70). `cash-book`: sổ quỹ tiền mặt (báo cáo, có xuất PDF).

**Luồng/Code chính.**
- cash-ledger: FE `FE/features/accounting/cash-ledger/` (index, SearchSection, TableSection, `cashLedger.rules.ts`) -> BFF `accounting/cash-ledger` (GET ``, GET `:membSlipNo/lines`, POST `check`, POST `delete`) -> RPC `GetListCashLedgerMaster`, `GetCashLedgerDetail`, `CheckCashLedger`, `DeleteCashLedger` (`SVC/domains/cash-ledger/cash-ledger.controller.ts`, service 722 dòng). Loại thao tác được: `ACTIONABLE_SLIP_TYPES = C10, C40, P30, P50, S70` (service:88); loại khác -> `SLIP_TYPE_NOT_SUPPORTED` (:374). Luồng xoá: `check` phân loại OK/WARN/BLOCK -> xác nhận -> `delete` (service:537-583: C10 xoá theo batch, C40 xoá từng phiếu trong vòng lặp có try/catch). Cảnh báo FirmBank dùng mã `CASH_LEDGER_FIRMBANK_REFERENCED_DELETE` (:444).
- cash-book: `FE/features/accounting/cash-book/` -> BFF `accounting/cash-book` (GET ``, GET `pdf`) -> RPC `GetCashBook` (`SVC/domains/cash-book/cash-book.service.ts` 345 dòng, repo `CashBookRepository`).
- Tài liệu: `notes/cash-ledger-delete-flow.md`, `notes/cash-ledger-user-flow.md`; spec `acc-spec-kit/specs/004-sprint4/tien-mat/danh-sach-thu-chi-tien-mat/spec.md` (US4 xoá hàng loạt), `005-sprint5/bao-cao-tien-mat/so-ke-toan-chi-tiet-quy-tien-mat`.

**Bảng DB.** Danh sách: `AC_CSBK_H_T`, `AC_GNR_SLIP_T`/`AC_BANH_T` (đọc), xoá do màn con. Sổ quỹ: đọc từ `CashBookRepository` (theo kỳ `findPeriodByDate`, `minFiscalYearStart`) — tên bảng chưa mở [Chưa xác minh].

**Test.** FE: `cash-ledger/__tests__/cashLedger.rules.test.ts`, `cash-book/__tests__/columnSwitches.test.ts`. BE: **không có file spec** trong `cash-ledger/` và `cash-book/` (đối chiếu tìm kiếm spec toàn repo cũng không thấy tham chiếu `CashLedgerService`/`CashBookService`).

**Điểm cần lưu ý (theo `notes/cash-ledger-delete-flow.md` §4 và đã đối chiếu code):** C40 không ghi `comAuditLog.record` khi xoá trong khi C10 có; C40 xoá từng phiếu trong vòng lặp, lỗi 1 phiếu bị nuốt cục bộ, các phiếu khác vẫn commit; màn riêng `/accounting/cash-payments` không có xoá hàng loạt, `/accounting/cash-receipts` gọi thẳng `DELETE /cash-receipts` không qua hub; C40 chỉ có BLOCK, không có WARN.

---

### G4-7 Sổ tiền gửi ngân hàng & bảng kê số dư ngân hàng (bank-book, bank-balance-statement) — Một phần

**Trạng thái.** Một phần: đủ FE/BFF/service/PDF nhưng test rất mỏng.

**Mục đích.** `bank-book`: sổ tiền gửi ngân hàng (báo cáo chi tiết, có PDF). `bank-balance-statement`: bảng kê số dư tiền gửi ngân hàng (có PDF). Lưu ý bảng kê số dư tiền gửi **có kỳ hạn** là tính năng khác (`term-deposit-ledger`, G4-8).

**Luồng/Code chính.**
- FE `FE/features/accounting/{bank-book,bank-balance-statement}/` (index, SearchSection, TableSection, store) -> BFF `accounting/bank-book` (GET ``, GET `pdf`) và `accounting/bank-balance-statement` (GET ``, GET `pdf`) -> RPC `BankBookService.GetBankBook` và `BankBalanceStatementService.GetBankBalanceStatement` -> `SVC/domains/bank-book/bank-book.service.ts` (324 dòng, `bank-book-date.ts`), `SVC/domains/bank-balance-statement/bank-balance-statement.service.ts` (264 dòng) với `BankBalanceStatementRepository.findPeriodByDate` + `SlipDefaultsRepository.acctTypeCdForPeriod` (service:139-159). PDF qua `SVC/domains/report-pdf/layouts/bank-balance-statement-pdf.labels.spec.ts` (có spec nhãn).
- Spec: `acc-spec-kit/specs/008-sprint8/specs-sprint8-deposit/specs/008-sprint8-deposit-module/deposit-module/Bảng kê số dư tiền gửi có kỳ hạn/spec_*.md` là cho dạng kỳ hạn; spec bank-book/bảng kê NH thường chưa tìm [không có spec trong nhóm này].

**Bảng DB.** Đọc `AC_CSBK_H_T`/`AC_GNR_SLIP_T`/tài khoản NH (`SY_BANK_T`...) qua repository; chưa mở SQL để liệt kê chính xác [Chưa xác minh].

**Test.** BE: `bank-book/bank-book.fx-acc-sbj.spec.ts` 3 test; `bank-balance-statement` chỉ có spec nhãn PDF; không có test FE (0 file `*.test.*` trong 2 thư mục FE).

**Điểm cần lưu ý.** Hai báo cáo cùng chia sẻ cách lấy kỳ kế toán (`findPeriodByDate`) và chế độ kế toán — nên gom helper; logic số dư/FX của bank-book chỉ có 3 test; sổ quỹ (`cash-book`) và sổ tiền gửi dùng cặp file `*-date.ts` trùng cấu trúc (28 dòng mỗi file).

---

### Chưa rõ / không xác minh được trong nhóm này

- Đường dẫn file `.proto` của các service (bank-payment, bank-cash-ledger, term-deposit-*...) chưa mở; chỉ dựa vào `@GrpcMethod` và BFF.
- G4-8: migration `1791400000000-TermDepositSettlement.ts` còn trong cây hiện tại nhưng SDD ledger ghi đã `git rm` khỏi MR (8e437af) và chỉ áp dụng cho `acc_sambu`; trạng thái trên develop/DB thật chưa biết. Cũng không xác minh được DB (không truy cập). `saas_template_acc.sql` không chứa `AC_TERM_DEPOSIT_T`, nên "2 dạng bảng" không đối chiếu được từ file template; chỉ thấy cách migration xử lý.
- G4-4: kết quả chạy Task 21 (E2E, đối soát legacy, kiểm tra (F)/(G)) không thấy; tên bảng công nợ AR/AP của B20/B50 chưa liệt kê.
- G4-5: spec B50 và FIRMBANK/CMS cho B50 (`bank-vendor-payment.write.ts`) chưa đọc.
- G4-1/2: không đọc import.service để xác nhận có/không bảng staging; không xác minh PO đã sign-off "Option B".
- G4-3/G4-7: SQL/bảng của `CashBookRepository`, `BankBookService` chưa mở; spec của bank-book/bảng kê NH thường không tìm thấy.
- Số `it/test` đếm bằng regex `^\s*(it|test)\(`, có thể bỏ sót `it.each`; không chạy test để xác nhận pass/fail.

---

## 7. Mua hàng, bán hàng, công nợ

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|---|---|---|---|
| G5-3 | Hóa đơn đầu vào (P60) | Một phần | `purchasing-invoice` đầy đủ (journal/FX/dup/cascade, 113 test) nhưng `purchase-invoice` cũ không có journal & không test; ledger SDD còn C1/C3 + Important chưa xác nhận đã xử lý |
| G5-1 | Chứng từ mua hàng | Một phần | TODO MSG_6886 TGXK còn mở thật; comment TODO service:1921 đã lỗi thời (cảnh báo xóa đã làm) |
| G5-5 | Chứng từ bán hàng | Một phần | Không có service.spec cho save; 8 bug CTBH-BUG chưa rõ đã fix; PDF đề nghị thanh toán qua BFF, không qua RPC |
| G5-2 | Mua dịch vụ + mua không hóa đơn | Một phần / Chưa xác minh đủ | Không có test backend; delete truyền `findReferencedSlipNos` rỗng; mua không hóa đơn là báo cáo Mẫu 02/TNDN |
| G5-6 | Hóa đơn đầu ra, đơn bán, DS bán | Một phần | Hệ mới KHÔNG phát hành HĐĐT (chỉ đọc E_INVO_STATUS); spec đơn bán chỉ là spec-draft; ds-ban-hang spec rỗng |
| G5-7 | Công nợ phải thu/phải trả | Một phần | Lõi ar-allocation/debt-offset test tốt; payable-summary(-admin), sales-summary không có spec; admin = nhóm theo Công trình |
| G5-4 | DS mua hàng/hóa đơn đầu vào | Một phần | Xóa không có bước check riêng: dòng hợp lệ bị xóa ngay ở lần gọi đầu |
| G5-8 | Phân bổ CK/phí, thuế dòng | Một phần | Bán hàng không có RPC phân bổ chiết khấu; 2 nơi phân bổ phí |

---

### G5-3 Hóa đơn đầu vào (ACPS10250000, SLIP_TYPE `P60`) — Một phần
**Phạm vi code:**
- proto: `clt-accounting/acc-proto/src/app/acc/purchasing_invoice/...` và `.../purchase_invoice/...` (2 service proto riêng) [Giả định đường dẫn theo quy ước; import `index.app.acc.purchase_invoice.service.v1` thấy ở service]
- service: `acc-service/src/domains/purchasing-invoice/` (7 RPC), `.../purchase-invoice/` (4 RPC); repo `infrastructure/postgresql/repositories/purchasing-invoice.repository.ts` (855 dòng), `purchase-invoice.repository.ts` (187 dòng)
- BFF: `acc-bff/src/presentations/purchasing-invoice/`, `.../purchase-invoice/`
- FE: `acc-fe/src/features/accounting/purchasing-invoice/` (+ `purchase-invoice/`), routes `acc-fe/src/routes/accounting/index.tsx:276` (`purchasing-invoices`) và `:278` (`purchase-invoices`); API `services/api/purchasingInvoices.ts`, `purchaseInvoices.ts`
- spec/plan: `acc-spec-kit/specs/005-sprint5/hoa-don-dau-vao-/hoa-don-dau-vao/ACPS10250000_*` (27 tài liệu, gồm `_Analysis_Migration_Plan.md`, `_NghiepVu.md`, `_Implementation_Changelog.md`); ledger `acc-spec-kit/.superpowers/sdd/plan/progress.md`. Lưu ý: KHÔNG có file `plan.md` ở đường dẫn brief nêu — plan nằm ở nơi khác/đã đổi tên [không xác minh]; legacy phân tích ở `infoplus_accounting/my-documents/hoadondauvao/`.

1. **Mục đích:** gắn hóa đơn GTGT đầu vào vào các phiếu mua (P30/P50) đã nhập: hạch toán thuế GTGT khấu trừ (Nợ 133x / Có 331x|111x|112x), đổi `TAXBIL_YN` phiếu nguồn, sinh sổ cái + dòng bù trừ công nợ. Không tạo phiếu nhập kho/công nợ gốc (`ACPS10250000_TongHop_TomTat_Note.md`).
2. **Yêu cầu:** quy tắc R1–R33 trong legacy-analysis; code trích dẫn R10 (HD_NO bắt buộc), R12 (khóa sổ), R13 (số chứng từ), R16 (trùng hóa đơn), R17 (hạn mức tiền mặt, env `11070`), R19/R20 (bút toán + AC_BANH_T), R21 (tính lại tỷ giá, `Env10050='1'`), R22 (claim dòng nguồn), R28 (kiểm tra xóa), R33 (phiếu tham chiếu) — `purchasing-invoice.service.ts:424-711`. Legacy: Sửa đổi "Ngày hạch toán" = chuyển sang chứng từ mới (Tổng hợp §4).
3. **Luồng:** `purchasing-invoice-list` -> "Thêm" mở `PurchaseSourcePickerModal` (chọn chứng từ chưa nhận hóa đơn, cùng NCC/loại tiền/tỷ giá) -> `buildInvoiceFromPendingSources.ts` dựng dòng thuế -> `PurchasingInvoiceWorkspace` (Supplier/Document/LineGrid) -> Lưu.
4. **FE:** Workspace + `purchasingInvoiceSaveValidation.ts`, `purchasingInvoiceLineCalc.ts`, `PurchasingInvoiceReferencesField.tsx`; 4 test tệp trong `__tests__/`.
5. **Backend:** `savePurchasingInvoice` (`service.ts:400`): validate -> exists -> `isBooksLocked` -> `findDuplicateInvoice` (`repository.ts:97`) -> `sumCashInvoiceTotal` -> cảnh báo trả về nếu `!data.force` (`:490`) -> `nextSlipNo` -> `resolvePurchasingInvoiceVoucherNo` (AC_SYS_AUTOID 131) -> `replaceTax`, `replacePayments`, journal (`buildPurchasingInvoiceJournalRows`), `debtOffsetRepo.replaceForSlip`, FX recalc, `claimSourceLines`, `relatedSlipRepo.replace`.
6. **API:** BFF `accounting/purchasing-invoices` GET list, `pending-sources`, `pending-source-lines`, `next-voucher-no`, `:membSlipNo`, POST, PUT `:membSlipNo`, DELETE (`controller.ts:32-101`) -> 7 RPC `GetListPurchasingInvoice/GetPurchasingInvoice/SavePurchasingInvoice/DeletePurchasingInvoices/SearchPendingInvoiceSources/NextVoucherNo/GetPendingInvoiceSourceLines` (`controller.ts:26-64`). Bản cũ `accounting/purchase-invoices`: GET/GET:id/POST/PUT/DELETE -> 4 RPC `Get/Save/Delete PurchaseInvoice(s)`.
7. **Bảng:** `AC_TAX_H_T` (header, khóa `MEMB_BUSNPERS_NO+CORP_CODE+MEMB_SLIP_NO`), `AC_TAX_PURCSALE_T` (dòng thuế), `AC_GNR_SLIP_T`, `AC_BANH_T`, `AC_REL_SLIP_T`, `AC_ITM_PURCSALE_T`/`AC_SVC_PURCSALE_T` (cột `REF_MEMB_SLIP_NO` đánh dấu dòng nguồn đã claim), `AC_SYS_AUTOID`.
8. **Phân quyền:** tenant/user qua `slip.tenant()/slip.userId()`; không thấy phân quyền theo menu ở tầng service [chưa xác minh phía BFF].
9. **Quyết định kỹ thuật:** kiểm tra trùng (`DUPLICATE_INVOICE_SLIP_TYPES` — 8 loại phiếu, khóa `CUST_CD+HD_NO+CLSF_NO+SPCF_NO`, không lọc ngày HĐ) có 3 chế độ qua `checkDuplicateInvoice(mode)` (`purchasing-invoice-validation.ts:10`): '2' block, '1' warn (xác nhận qua `force`), '0' bỏ qua; nguồn mode từ `slipDefaultsRepo.envFlags().invoiceDupMode`. Cảnh báo có thể ghi đè = `warnings[]` + `force` (mẫu chung của nhóm này). Xóa: block cứng khi khóa sổ/đã dùng đối trừ công nợ, cảnh báo mềm khi đã kê khai thuế (`PURCHASING_INVOICE_TAX_DECLARED`), rồi `deleteInvoiceCascade` (`repository.ts:758`, xóa REL_SLIP/journal/BANH/tax... rồi hoàn trả dòng nguồn qua `revertSourceLines`).
10. **Lỗi:** reject codes `TAX_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `REQUIRED_FIELD{BIZ_CD|HD_NO}`, `NOT_FOUND`, `BOOKS_LOCKED`, `INVOICE_DUPLICATE`; warning `CASH_INVOICE_LIMIT_EXCEEDED`; xóa: `BOOK_LOCKED`, `HAS_DEBT_OFFSET` (MSG_6587/MSG_80052), MSG_6098.
11. **Test:** `purchasing-invoice.service.spec.ts` 41 `it`, `purchasing-invoice-validation.spec.ts` 8, `purchasing-invoice.repository.spec.ts` 43, `purchasing-invoice-list.service.spec.ts` 21 (các số đếm theo regex `it(`/`test(`) + 4 file test FE. Changelog xác nhận TẤT CẢ test repository mock `EntityManager.query` và chỉ assert chuỗi SQL — đã gây lỗi thật `column "slip_no" does not exist` (2026-09-30). `purchase-invoice` (bản cũ): không có spec trong thư mục domain và grep `*.spec.ts` toàn acc-service không thấy tham chiếu -> không có test backend.
12. **Thách thức/đề xuất:**
 - `purchase-invoice.service.ts` comment ghi rõ "Journal generation and the account-flag validation are not here yet" -> bản cũ là khung, không hạch toán; cần xác định route nào trên menu và loại bỏ bản trùng. Hai màn cùng SLIP_TYPE `P60` tồn tại song song (routes `:276` và `:278`).
 - Ledger SDD (`progress.md`, file mtime 2026-09-29) kết thúc ở review cuối với C1 (bff ValidationPipe `whitelist:true` làm rơi trường), C2 (dòng nguồn ở mức voucher thay vì dòng chi tiết), C3 ("Thêm" từ chế độ xem ghi đè hóa đơn cũ) + 8 Important (I1 claim race, I2 trường bắt buộc, I3 ACCT_CD theo banjeYn, I4 thiếu i18n...) và "Not yet actioned". Code service mới hơn (mtime 2026-11-19) và đã có RPC `GetPendingInvoiceSourceLines` + `refDspySeq: line.dspySeq` (`buildInvoiceFromPendingSources.ts:106`) nên C2 [Giả định] đã xử lý; C1/C3/I1.. chưa xác minh. R10/HD_NO nay đã bắt buộc (`service.ts:424`) -> I2 một phần đã sửa.
 - Thiếu integration test trên Postgres thật cho CTE+UNION phức tạp.

---

### G5-1 Chứng từ mua hàng (ACPS10100000, `purchase-slip`) — Một phần
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/purchase_slip/...` [Giả định theo quy ước]; `PurchaseSlipService` 11 RPC
- service: `acc-service/src/domains/purchase-slip/` (service 2376 dòng, import service/rules, `purchase-fee-allocation.repository.ts`); repo `infrastructure/postgresql/repositories/purchase-slip.repository.ts` (943 dòng)
- BFF: `acc-bff/src/presentations/purchase-slip/purchase-slip.controller.ts` (+ `ReportPdfUsecase` cho in)
- FE: `acc-fe/src/features/accounting/purchase-slip/` (route `acc-fe/src/routes/accounting/index.tsx:273` `purchase-slips`)
- spec: `acc-spec-kit/specs/003-sprint3/mua-hang/chung-tu-mua-hang/{spec.md,summary.md,test-cases.md}` (9 User Story, ~57 mục FR-), `specs/007-sprint7/chung-tu-mua-hang/import-excel/` và `.../print/` (đủ spec/plan/tasks/contracts)

1. **Mục đích:** lập chứng từ mua hàng (hàng hóa/dịch vụ) -> nhập kho, ghi công nợ NCC, thuế GTGT, thanh toán ngay, phân bổ chi phí/chiết khấu.
2. **Yêu cầu:** spec 003: US1-9 (lập/lưu/xóa/sửa, đính HĐ GTGT, loại giao dịch, thanh toán ngay P2, phân bổ chi phí P2, phân bổ chiết khấu P3, quy cách P3, thuế suất mặc định theo Item P2); `[Validation Rules]` tại spec.md:559. Legacy `ACPS10100000.cs:640-760` (OnToolBarModify/QuickModify/Delete), `USP_ACPS20100000_VALIDATE_DELETE` TYPE_CHECK 1/2.
3. **Luồng:** list (`PurchaseSlipListView`) -> `SlipEditor` (header tabs, `ItemGrid`, `TaxGrid`, `PurchaseCostPanel`, `InvoiceDocumentPanel`) -> modal phân bổ chi phí/chiết khấu, `SpecificationEntryModal`, `import/PurchaseSlipImportExcel.tsx`, in qua `purchasePrintTemplates.ts`.
4. **FE:** 17 file test trong `__tests__/` (slipSaveValidation, taxRowSync, slipTotals, feeAllocationGuard, purchasePrintTemplates, purchaseSlipExport...).
5. **Backend:** `savePurchaseSlip` (`service.ts:1255`): kiểm ngày -> nextSlipNo -> `assertPurchaseSlipMutable` -> envFlags -> `assertNoCellErrors` -> `recalcLine` từng dòng -> `saveHeader`, `replaceItems`, `replaceAttributeDetails`, `replaceFeeAllocations`, `replaceTax`, `savePayment` -> `buildJournal` -> `journalRepo.replaceForSlip` + `debtOffsetRepo.replaceForSlip` (`:1443-1597`). `findPurchaseSlipBlockers` (`:1930`) dùng chung cho Sửa/Sửa nhanh/Lưu/Xóa; `findDeleteWarnings` (`:2098`).
6. **API:** BFF `accounting/purchase-slips`: GET list, `next-voucher-no`, `fee-sources`, `:membSlipNo`, `:membSlipNo/edit-check`, POST, PUT, POST `:id/distribute-fee`, `:id/distribute-discount`, DELETE, POST `import-excel/validate` & `import-excel/save`, POST `print` -> RPC: `GetListPurchaseSlip, GetPurchaseSlip, SavePurchaseSlip, DeletePurchaseSlips, NextVoucherNo, SearchFeeSourceSlips, DistributeFee, DistributeDiscount, ValidatePurchaseSlipEdit, ValidatePurchaseSlipImport, ImportPurchaseSlips` (`controller.ts:51-112`). `print` KHÔNG qua RPC của domain mà gọi `ReportPdfUsecase.printReport` (template từ `PURCHASE_SLIP_PRINT_CODES`, 400 `UNSUPPORTED_PURCHASE_SLIP_TEMPLATE`).
7. **Bảng:** `AC_PURCSALE_H_T`, `AC_ITM_PURCSALE_T`, `AC_SVC_PURCSALE_T`, `AC_TAX_H_T`/thuế, `AC_ADD_FEE_T` (phân bổ chi phí), `AC_GNR_SLIP_T`, `AC_BANH_T`, `AC_BAND_T`, `AC_REL_SLIP_T`, `AC_TRANSFER_H_T/D_T` (kiểm tra xuất kho sau). Cần TABLES entry cho `AC_CAL_TGXK_DICH_DANH_D_T` (chưa có).
8. **Phân quyền:** tenant/user qua context; chưa xác minh phân quyền theo nút.
9. **Quyết định:** edit blockers gộp trong 1 câu SQL theo thứ tự legacy (`repository.ts:674`); TYPE_CHECK=2 là cảnh báo xóa ghi đè được, TYPE_CHECK=1 là chặn; tính toán dòng dùng `recalcLine` phía server (không tin số FE).
10. **Lỗi:** `SLIP_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `REQUIRED_FIELD`, `NOT_FOUND`, `ALL_REFERENCED`, `PURCHASE_SLIP_FEE_RATE_EXCEEDS_100`, delete warning `PURCHASE_SLIP_STOCK_ISSUED_AFTER` (MSG_6590), `PURCHASE_SLIP_VAT_DECLARED` (MSG_6098), MSG_6034/6587.
11. **Test:** `purchase-slip.service.spec.ts` 104 `it`, `purchase-slip-import.service.spec.ts` 37, `purchase-slip-import.rules.spec.ts` 21, `purchase-fee-allocation.repository.spec.ts` 9; FE 17 file. Không test: SQL thật (mock manager), MSG_6886.
12. **Thách thức/đề xuất:** (a) **TODO MSG_6886 (TGXK đích danh) còn mở thật** — `purchase-slip.repository.ts:670`: dữ liệu có (`AC_CAL_TGXK_DICH_DANH_D_T."MEMB_SLIP_NO_CT"` + env 10030 trong `SY_ENV_SET_T`) nhưng chưa có entry `TABLES`/repository, nên sửa chứng từ đã được dùng làm TGXK đích danh KHÔNG bị chặn; (b) **comment TODO ở `purchase-slip.service.ts:1921` đã lỗi thời** — nói MSG_6590/MSG_6098 "chưa nối" nhưng `findDeleteWarnings` (`repository.ts:762`, gọi tại `service.ts:2098`) đã trả `PURCHASE_SLIP_STOCK_ISSUED_AFTER`/`PURCHASE_SLIP_VAT_DECLARED`; cần dọn comment; (c) service 2376 dòng nên tách (journal/validate/import).

---

### G5-5 Chứng từ bán hàng (ACSA10100000, `sales-slip`, SLIP_TYPE `S30`) — Một phần
**Phạm vi code:**
- proto: `SalesSlipService` 10 RPC (`acc-proto/src/app/acc/sales_slip/...` [Giả định đường dẫn])
- service: `acc-service/src/domains/sales-slip/` (`sales-slip.service.ts` 1307 dòng, `sales-slip-cktm.ts`, `sales-slip-purcsale.ts`, `sales-slip-import.*`, `sales-slip-tgxk.types.ts`); journal dùng chung `domains/slip-common/sales-journal.ts` (`buildSalesJournal` :717); repo `infrastructure/postgresql/repositories/sales-slip.repository.ts`
- BFF: `acc-bff/src/presentations/sales-slip/sales-slip.controller.ts`
- FE: `acc-fe/src/features/accounting/sales-slip/` (+ `paymentRequest/`, 23 file test)
- spec: `acc-spec-kit/specs/005-sprint5/ban-hang/chung-tu-ban-hang/{spec.md,test-cases.md,bugs.md,legacy-analysis.md,user-flow.md}`

1. **Mục đích:** lập chứng từ bán hàng: doanh thu, giá vốn/TGXK, chiết khấu, thuế GTGT, thu tiền ngay hoặc công nợ; đề nghị thanh toán; liên kết đơn bán hàng và hóa đơn đầu ra.
2. **Yêu cầu:** spec.md có 13 User Story (US1 tra cứu, US2 sửa/xóa/nhân bản, US3 xem công nợ KH, US5 đề nghị thanh toán, US6 đính hóa đơn, US7-9 loại giao dịch/thu tiền, US10 chiết khấu thương mại tổng, US11 phân bổ chiết khấu, US13 sửa CT khi HĐ đầu ra chưa phát hành: không thêm/xóa dòng, không đổi thuế suất/khách hàng); chặn xóa khi đã phát hành HĐĐT (V2, MSG_6105).
3. **Luồng:** `SalesSlipListView` -> `SlipEditor` (header tabs, `ItemGrid`, `CostGrid`, `InvoiceTransactionPanel`), modal `TgxkInboundLayerPickerModal`, `CktmSourcePickerModal`, `paymentRequest/SalesPaymentRequestPreviewModal`.
4. **FE:** quy tắc dòng ở `salesDetailRowSync.ts`, `salesJournalRange.ts`, `salesAccountCheck.ts`, `cktmTotalDiscount.ts`; `salesSlipSaveIssues.ts` gom lỗi.
5. **Backend:** `saveSalesSlip` (`service.ts:552`): header/detail/ngày bắt buộc -> envFlags + `corpAcctTypeCd` -> `assertNoCellErrors` (:626) -> `buildTaxRows` (:744) -> `buildPaymentRows` (:766) -> `buildSalesJournal` (:842) -> `journalRepo.replaceForSlip`, `debtOffsetRepo.replaceForSlip` (:857-862) -> `buildCktmBandRows` (:873) -> `saleOrderRepo.updateStatus` (:908, cập nhật trạng thái đơn bán). `findSalesSlipBlockers` (:1040) = BOOK_LOCKED + `SALES_SLIP_E_INVOICE` + `findEditBlockers`.
6. **API:** BFF `accounting/sales-slips`: GET list, `next-voucher-no`, `tgxk-layers`, `cktm-sources`, `:id/edit-check`, `:id`, POST, PUT, DELETE, POST `import-excel/validate|save`, POST `payment-request/pdf` -> RPC `GetListSalesSlip, GetSalesSlip, SaveSalesSlip, DeleteSalesSlips, NextVoucherNo, SearchTgxkLayers, ValidateSalesSlipEdit, SearchCktmSources, ValidateSalesSlipImport, ImportSalesSlips` (`controller.ts:48-137`). PDF giấy đề nghị thanh toán: BFF tự gom payload (`controller.ts:81-125`: công ty, KH, dòng hàng, tổng, TK ngân hàng, SĐT) rồi `ReportPdfUsecase.printReport` với `REPORT_PDF_CODES.SALES_PAYMENT_REQUEST` (mã `ACSA10100000_PAY`) — không có RPC trong acc-service; chỉ cho đúng 1 template (400 `UNSUPPORTED_PAYMENT_REQUEST_TEMPLATE`). Dữ liệu từ form hiện tại (preview), không đọc DB.
7. **Bảng:** `AC_PURCSALE_H_T`, `AC_ITM_PURCSALE_T`, `AC_TAX_H_T` (`SLIP_TYPE='S30'`, cột `E_INVO_STATUS`, `BIL_CD`), `SY_ENV_BILL_T` (`EIN_YN`), `AC_GNR_SLIP_T`, `AC_BANH_T`, bảng CKTM band, đơn bán (`AC_SALE_ORDER*` [Giả định tên]), TGXK layers.
8. **Phân quyền:** chưa xác minh.
9. **Quyết định:** chặn xóa theo e-invoice dựa trên trạng thái trong `AC_TAX_H_T.E_INVO_STATUS IN ('1','2','4','7','10')` và `SY_ENV_BILL_T.EIN_YN='1'` (`repository.ts:390-410`) — hệ mới ĐỌC trạng thái, không tự phát hành (xem G5-6). Journal tính ở server (`slip-common/sales-journal.ts`), không tin FE.
10. **Lỗi:** `SLIP_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `REQUIRED_FIELD`, `NOT_FOUND`, `ALL_REFERENCED`, `CKTM_SOURCE_DUPLICATED/USED/NOT_FOUND`, `BOOK_LOCKED`, `SALES_SLIP_E_INVOICE`.
11. **Test:** trong thư mục domain có `sales-slip-cktm.spec.ts` 7, `import.build` 6, `import.rules` 30, `purcsale` 2, `delete` 5, `mappers` 17 `it`; **KHÔNG có `sales-slip.service.spec.ts`** (save/journal không test ở mức service); `slip-common/sales-journal.spec.ts` test bộ dựng bút toán. FE 23 file test.
12. **Thách thức:** `bugs.md` có 8 bug `CTBH-BUG-0001..0008` (mặc định Open, spec không ghi trạng thái đã sửa): TK tiền/doanh thu/CK/thuế không tự điền theo Dải TK (0001/0002, ưu tiên High), thông báo ngày hạch toán sai chiều (0003), tổng tiền ngoại tệ sai khi tỷ giá>1 (0005), đổi tỷ giá không tính lại thuế (0007) — [chưa xác minh đã fix hay chưa]. Cần test service-level cho `saveSalesSlip`; US13 (khóa một phần) chưa tìm thấy ép buộc phía service [chưa xác minh].

---

### G5-2 Chứng từ mua dịch vụ (`service-purchase`, SLIP_TYPE `P50`) và Mua hàng không hóa đơn (`purchase-without-invoice`) — Một phần (mua dịch vụ) / Chưa xác minh đủ (mua không hóa đơn)
**Phạm vi code:**
- proto: `ServicePurchaseService` 11 RPC; `PurchaseWithoutInvoiceService` 1 RPC (`GetPurchaseWithoutInvoice`)
- service: `acc-service/src/domains/service-purchase/` (service 1162 dòng, import service 946 dòng, `service-purchase-voucher.ts`); `domains/purchase-without-invoice/` (builder/normalize/service, 5 file); repo `service-purchase.repository.ts`, `purchase-without-invoice.repository.ts`
- BFF: `acc-bff/src/presentations/service-purchase/`, `.../purchase-without-invoice/`
- FE: `acc-fe/src/features/accounting/service-purchase/` (~60 file, kèm `import/`), `.../purchase-without-invoice/`
- spec: `acc-spec-kit/specs/003-sprint3/mua-hang/chung-tu-mua-dich-vu/{spec.md,legacy-analysis.md,test-cases.md}` (6 US); mua không hóa đơn là báo cáo "Bảng kê mua vào không hóa đơn": `specs/007-sprint7/bao-cao-kr/bang-ke-mua-vao-khong-hoa-don/spec.md` (Mẫu 02/TNDN, "Đã chốt")

1. **Mục đích:** (a) lập chứng từ mua dịch vụ: công nợ NCC, VAT, thanh toán ngay, tick "Là chi phí mua hàng" và phân bổ CPMH vào phiếu mua hàng; (b) báo cáo bảng kê hàng hóa/dịch vụ mua không có hóa đơn (Mẫu 02/TNDN).
2. **Yêu cầu:** US1 lập mới P1, US2 lưu/xóa/sửa P1, US3 "Là chi phí mua hàng" P2, US4 đính HĐ GTGT P2, US5 chưa thanh toán/thanh toán ngay P1, US6 phân bổ chiết khấu P3.
3. **Luồng:** `ServicePurchaseListView` -> `SlipWorkspace` (header, `ItemGrid`, `TaxItemGrid`, `InvoiceHeaderForm`) -> `FeeAllocateModal` (phân bổ CPMH), `PurchaseSlipLinePickerModal`, import Excel (`import/ServicePurchaseImportExcel.tsx`), in (`useServicePurchasePrint.tsx`). Mua không hóa đơn: `SearchSection` + `TableSection`.
4. **FE:** thuần lưới + `slipSaveValidation.ts`, `taxVatCalc.ts`, `slipTotals.ts`.
5. **Backend:** `saveServicePurchase` (`service.ts:219`): header/detail -> `SLIP_DT_OUTSIDE_FISCAL_YEAR` -> `BOOKS_LOCKED` (:247) -> `assertNoCellErrors` (:299) -> `ACCT_CD` bắt buộc -> kiểm trùng hóa đơn (:318-333) -> `buildTaxRows` (:395) -> `replaceJournalForSlip` (:442, `recalcLine` + cờ TK). Phân bổ CPMH: `searchFeeAllocationTargets/getFeeAllocationStatus/saveFeeAllocation/cancelFeeAllocation` (:495-700). `getPurchaseWithoutInvoice` kiểm `fromDt >= findMinFiscalStart` (`DATE_BEFORE_FISCAL_START`), `loadLines` rồi phân trang bằng bộ dựng trong bộ nhớ.
6. **API:** BFF `accounting/service-purchases`: GET list, `next-voucher-no`, `fee-allocation-targets`, `:id`, POST, PUT, DELETE, GET/POST/DELETE `:id/fee-allocation`, POST `import-excel/validate|save`, POST `print`; -> RPC `GetListServicePurchase, GetServicePurchase, SaveServicePurchase, NextVoucherNo, DeleteServicePurchases, SearchFeeAllocationTargets, GetFeeAllocationStatus, SaveFeeAllocation, CancelFeeAllocation, ValidateServicePurchaseImport, ImportServicePurchases` (`controller.ts:48-116`). BFF `accounting/purchase-without-invoice` GET + GET `pdf` -> RPC `GetPurchaseWithoutInvoice`.
7. **Bảng:** `AC_PURCSALE_H_T`, `AC_SVC_PURCSALE_T`, `AC_TAX_H_T`, `AC_GNR_SLIP_T`, `AC_BANH_T`, bảng phân bổ phí (qua `feeAllocationRepo`).
8. **Phân quyền:** chưa xác minh.
9. **Quyết định kỹ thuật:** kiểm trùng hóa đơn ở màn này khác `purchasing-invoice`: chỉ hard-reject khi `invoiceDupMode === '2'`, khóa gồm `slipType, custCd, hdNo, clsfNo, spcfNo, taxbillIsuDt` qua `findDuplicateTaxInvoice` (`service.ts:320-333`), reject `INVOICE_DUPLICATE`; xóa dùng `runPurcsaleDeleteBatch` chung với purchase-slip/cash-payment.
10. **Lỗi:** `SLIP_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `REQUIRED_FIELD{BIZ_CD|ACCT_CD}`, `SLIP_DT_OUTSIDE_FISCAL_YEAR`, `BOOKS_LOCKED`, `NOT_FOUND`, `INVOICE_DUPLICATE`, `DATE_BEFORE_FISCAL_START`.
11. **Test:** backend: **không có `*.spec.ts` trong `domains/service-purchase` và `domains/purchase-without-invoice`; grep toàn `acc-service/src` cho `ServicePurchase|service-purchase` trong `*.spec.ts` chỉ trúng `purchasing-invoice-list.service.spec.ts` (tham chiếu, không test domain)** -> save/phân bổ/import ~2000 dòng không có test backend; FE chỉ `service-purchase/__tests__/slipDuplicate.test.ts` và `purchase-without-invoice/__tests__/query.test.ts`.
12. **Thách thức:** (1) `deleteServicePurchases` truyền `findReferencedSlipNos: () => Promise.resolve([])` (`service.ts:~484`) nên không bao giờ trả `ALL_REFERENCED`/chặn theo tham chiếu — cần đối chiếu với legacy; (2) quy tắc trùng hóa đơn ở 3 màn (purchasing-invoice, service-purchase, cash/bank-payment) mỗi nơi một khóa — nên gom về một hàm; (3) thiếu test backend cho domain lớn này; (4) mua không hóa đơn: chưa mở repository (`purchase-without-invoice.repository.ts`) nên chưa xác minh SQL.

---

### G5-6 Hóa đơn đầu ra, đơn bán hàng, danh sách bán — Một phần (hóa đơn đầu ra) / Một phần-Hoàn chỉnh có điều kiện (đơn bán hàng) / Chưa xác minh đủ (danh sách bán)
**Phạm vi code:**
- proto: `SalesInvoiceService` 4 RPC, `SalesInvoiceListService` 6 RPC, `SaleOrderService` 9 RPC, `SalesListService` 3 RPC
- service: `acc-service/src/domains/{sales-invoice,sales-invoice-list,sale-order,sales-list}/`; migration `acc-service/src/infrastructure/postgresql/migrations/1791100000000-SalesInvoicePaymentTerm.ts` (+ `__tests__/...spec.ts`)
- BFF: `acc-bff/src/presentations/{sales-invoice,sales-invoice-list,sale-order,sales-list}/` -> `accounting/sales-invoices`, `sales-invoice-lists`, `sales-orders`, `sales-lists`
- FE: `acc-fe/src/features/accounting/{sales-invoice,sale-order,...}/`
- spec: `acc-spec-kit/specs/005-sprint5/hoa-don-dau-ra/hoa-don-dau-ra/{spec.md,legacy-analysis.md,bugs.md}`; `specs/005-sprint5/ban-hang/don-ban-hang/{spec-draft.md,legacy-analysis.md,test-cases.md,bugs.md}` (chỉ có `spec-draft.md`, chưa có `spec.md` chốt); `specs/005-sprint5/ban-hang/ds-ban-hang/` thư mục rỗng

1. **Mục đích:** Hóa đơn đầu ra (`SLIP_TYPE='S40'`) lập/xem/sửa/xóa hóa đơn GTGT bán ra, có thể gộp nhiều chứng từ bán hàng vào 1 hóa đơn; đơn bán hàng (ACSA10110000, voucher category 109); danh sách bán để tra cứu.
2. **Yêu cầu:** spec hóa đơn đầu ra: mỗi lần Lưu kiểm tình trạng hoạt động DN theo MST (US3) và kiểm trùng số hóa đơn theo cấu hình tenant (US4); Δ4 cho thêm/xóa dòng khi sửa hóa đơn độc lập; Δ9 "Xuất hóa đơn ngay" -> mở hóa đơn chế độ Xem, ẩn Sửa/Xóa, ghi chú "Sửa tại Chứng từ bán hàng"; Δ15 sửa thuế dòng gộp cập nhật đúng dòng CT nguồn.
3. **Luồng:** list -> `InvoiceWorkspace` (`GroupPanel`, `SalesSlipPickerModal`, `invoiceFromSalesSlips.ts`, `InvoiceLineGrid`, `buildSalesInvoicePrintBody.ts` cho in); đơn bán: `sale-order/` (components/hooks/import).
4. **FE:** `__tests__` có trong cả hai feature (không đếm).
5. **Backend:** `SalesInvoiceService` (`sales-invoice.service.ts`): header là chính chứng từ (không ghi `AC_SALE_H_T`); gộp qua bảng `AC_TAX_PURCSALE_GROUP_VOUCHER_T` khóa `TAX_H_ID_GROUP`; Lưu/Xóa lật `TAXBIL_YN` nguồn '4' (đã lập HĐ)/'2' (mở lại) trên `AC_SALE_H_T` + `AC_PURCSALE_H_T` và ghi/xóa `HD_NO` nguồn; **không sinh bút toán** (đúng legacy Phụ lục B §B.1); Sửa/Xóa dùng chung rule engine `SalesInvoiceListService` (xóa V1-V13, `ValidateEditSalesInvoice`). Chặn `INVOICE_EDIT_AT_SALES_SLIP` khi S30 đã tự phát hành hóa đơn (`service.ts:375-383`). Comment đầu lớp (`:76-80`): "Slip picker / delete guards still TBD" — cần đối chiếu vì list service đã có rule xóa.
6. **API:** `sales-invoices`: POST `print`, GET, GET `:id`, POST, (PUT/DELETE chưa liệt kê hết) -> `GetListSalesInvoice/GetSalesInvoice/SaveSalesInvoice/DeleteSalesInvoices`; `sales-invoice-lists` -> `GetSalesInvoiceListDefaults/Search/Detail/Members/Delete/ValidateEdit`; `sales-orders` -> `GetSaleOrderDefaults, NextSaleOrderVoucherNo, SearchSaleOrders, GetSaleOrder, SaveSaleOrder, DeleteSaleOrders, UpdateSaleOrderStatus, ValidateSaleOrderImport, ImportSaleOrders`; `sales-lists` -> 3 RPC.
7. **Bảng:** `AC_TAX_H_T` (+ cột mới `NUMBER_OF_DEBIT_DAY`, `PAYMENT_TERM` do migration `1791100000000`: `ADD COLUMN IF NOT EXISTS`, lặp trên schema `saas_template_acc` và mọi `acc_%`, `down()` drop lại; legacy không có hai cột này), `AC_TAX_PURCSALE_GROUP_VOUCHER_T`, `AC_SALE_H_T`, `AC_PURCSALE_H_T`; đơn bán: bảng đơn bán [chưa mở repository].
8. **Phân quyền:** chưa xác minh.
9. **Quyết định/độ dài số chứng từ:** `LONG_VOUCHERNO_CATEGORIES = {104, 109}` -> `VOUCHERNO_MAX_LEN_LONG = 50` (`slip-common/voucher-number.ts:19-31`, theo `ACMA10650000.CheckMaxleng`); `SALE_ORDER_VOUCHER_CATEGORY = 109` (`sale-order.constants.ts:2`); các category khác dùng `VOUCHERNO_MAX_LEN` (giá trị 20 theo comment).
10. **Lỗi:** `TAX_HEADER_REQUIRED`, `DETAIL_REQUIRED`, `INVOICE_DELETED`, `INVOICE_EDIT_AT_SALES_SLIP`, `INVOICE_SOURCE_NOT_OPEN`, `TAX_HEADER_MISSING`, msgCd từ rule engine qua `editRefusalKey`.
11. **Test:** sales-invoice: `rules.spec` 16 + `service.spec` 17 (`get.spec` 0 `it`); sales-invoice-list `service.spec` 4; sale-order: `service.spec` 17, `import.rules` 30, `validate` 6, `calc` 7, `defaults` 5, `totals` 3, `slip-eligibility` 1; sales-list: 3 + 1 (chỉ mặc định ngày). Không thấy spec cho truy vấn `SearchSalesList`.
12. **Hệ mới có phát hành hóa đơn điện tử chưa? — KHÔNG.** (a) Grep `vnpt|misa|viettel|bkav` trong `acc-service/src` và `acc-bff/src` không có kết quả -> không tích hợp nhà cung cấp HĐĐT; (b) `AC_EINV_H_T` chỉ xuất hiện ở `partner-merge.service.ts:116` (gộp đối tác), `tax-declaration-list.repository.ts:465` (`UPDATE ... SET "MIS_YN"='0'`), và `sales-vat-statement.repository.ts:18` ghi rõ "Branch ⑤ (replacement e-invoices, AC_EINV_H_T INV_ST='6') is not ported"; (c) trạng thái phát hành chỉ được ĐỌC từ `AC_TAX_H_T.E_INVO_STATUS` (`sales-slip.repository.ts:405`, `sales-invoice-list.repository.ts:439,669`) để khóa sửa/xóa, trạng thái do hệ thống ngoài/legacy ghi [Giả định]. Đề xuất: xác nhận với PO ai ghi `E_INVO_STATUS`; nếu cần phát hành thì thiết kế riêng tích hợp. Thêm: `spec-draft.md` đơn bán chưa chốt; `ds-ban-hang` rỗng nên danh sách bán không có spec.

---

### G5-7 Công nợ phải thu/phải trả (ar-allocation, debt-offset, payables/*, receivable-*, sales-summary, due-invoices) — Một phần (báo cáo đọc) / Hoàn chỉnh có điều kiện (lõi tính toán) / Chưa xác minh (SQL từng báo cáo)
**Phạm vi code:**
- service: `acc-service/src/domains/slip-common/ar-allocation/` (calc, fifo, journal, rows, snapshot, profile), `slip-common/debt-offset.ts`; `domains/{payables,payable-summary,payable-summary-admin,payable-detail,payable-detail-admin,payable-detail-by-invoice,receivable-summary,receivable-summary-admin,receivable-detail,receivable-detail-admin,receivable-detail-by-invoice,sales-summary}/`; repo trong `infrastructure/postgresql/repositories/` (`ar-allocation.repository.ts`, `payable-summary-admin.repository.ts`, `payable-summary.repository.ts`...)
- BFF: `acc-bff/src/presentations/{payables,payable-summary,payable-summary-admin,payable-detail-by-invoice,receivable-detail-by-invoice,receivable-summary-admin,sales-summary,...}`; `presentations/common/dto/due-invoices.dto.ts`
- FE: `acc-fe/src/features/accounting/{payables-list,payable-*,receivable-*,sales-summary}/`
- spec: `acc-spec-kit/specs/003-sprint3/mua-hang/danh-sach-cong-no/spec.md`; `specs/006-sprint6/bao-cao-ban-hang/{tong-hop-ban-hang,tong-hop-cong-no-phai-thu[-mau-quan-tri],chi-tiet-cong-no-phai-thu-khach-hang[-mau-quan-tri],chi-tiet-cong-no-phai-thu-theo-hoa-don}`; `specs/006-sprint6/bao-cao-mua-hang/{tong-hop-cong-no-phai-tra[-mau-quan-tri],chi-tiet-cong-no-phai-tra-ncc[-mau-quan-tri],chi-tiet-cong-no-phai-tra-theo-hoa-don,NOTE-2-man-chi-tiet-cong-no-phai-tra.md}`

1. **Mục đích:** (a) lõi ghi: bù trừ công nợ (`AC_BANH_T`) khi chứng từ tiền/mua/bán và phân bổ phiếu thu vào các khoản phải thu mở theo FIFO; (b) báo cáo đọc: danh sách công nợ, tổng hợp/chi tiết phải thu-phải trả, theo hóa đơn, hóa đơn đến hạn, tổng hợp bán hàng.
2. **Yêu cầu:** R24 (nút "Phân bổ" = tô nợ từ cũ nhất), R29 (đẩy số đã chọn của dòng gộp xuống các dòng `AC_BANH_T`), E2 (gộp dòng dialog), R36/R37 (khóa `DSPY_SEQ` khớp `AC_GNR_SLIP_T`; mã nguồn legacy `GetBanH_Banje_Create_Data`) — trích từ comment đầu `ar-allocation-fifo.ts:1-9`, `debt-offset.ts:1-14`. Báo cáo: mỗi báo cáo có spec 006 riêng; "Mẫu quản trị" có route `/accounting/payable-detail-admin` (legacy `RVRP63191000`/`ACRP63191000`) và `/accounting/payable-summary-admin` (`RVRP63160000`/`ACRP63160000`).
3-4. **Luồng/FE:** màn báo cáo gồm bộ lọc kỳ + bảng phân trang; due-invoices là popup/widget "hóa đơn đến hạn" (cũng dùng ở `accountant-dashboard/DueWidget.tsx`). [FE từng báo cáo chưa mở chi tiết].
5. **Backend:** lõi ghi là hàm thuần không I/O (`allocateFifo`, `groupRows`, `splitGroup`; số tiền DECIMAL(21,6) truyền dạng chuỗi, `roundAmount` theo `roundingMode`); `debt-offset.ts`: mỗi dòng lưới x 2 phía (`'3'` nợ/`'4'` có) sinh dòng `AC_BANH_T` chỉ khi phía đó có mã đối tác, TK hạch toán là TK bù trừ (`AccountFlags.banjeYn`, `banjeDebCrd` khớp phía) và tiền khác 0; nhánh `dtTempBanD` legacy là mã chết, không port. Báo cáo: mẫu chung = `normalize*` (chuẩn hóa query) -> kiểm tenant (`TENANT_REQUIRED`) -> `findMinFiscalStart` (`DATE_BEFORE_FISCAL_START`) -> `findPeriodByDate` + `acctTypeCdForPeriod` -> `repo.list(tenant, filter, period, acctTypeCd, paging)` -> trả `{items,total,totals,page,pageSize}` (ví dụ `payable-summary-admin.service.ts:29-65`).
6. **API:** `accounting/payables` (2 RPC `GetListPayablesMaster/Detail`), `payable-summary` (3 RPC `GetPayableSummary, ...DepartmentTotals, ...GroupRows`), `payable-summary-admin` (1 RPC), `payable-detail-by-invoice` (`GetPayableDetailByInvoice`, `GetDueInvoices`; BFF `POST due-invoices` ở cả `payable-detail-by-invoice` và `receivable-detail-by-invoice`), `sales-summary` (`GetSalesSummary`, `GetSalesSummaryByItemGroup`). DTO `DueInvoicesDto extends PagingDto` (từ/đến ngày hạch toán dạng `YYYYMMDD`...).
7. **Bảng:** `AC_BANH_T` (bù trừ), `AC_GNR_SLIP_T`, dữ liệu số dư đầu kỳ đối tác, `SH_CNSTRTN_T` (tên công trình), bảng kỳ kế toán.
8. **Phân quyền:** tenant bắt buộc; không xác minh phân quyền theo vai trò.
9. **Quyết định kỹ thuật — khuôn báo cáo chung và -admin vs thường:** cả hai cùng khuôn normalize -> fiscal-start guard -> period/acctType -> repo.list. Khác biệt xác minh được: bản `-admin` ("Mẫu quản trị") **chỉ lấy dòng có mã Công trình và nhóm theo `CNSTRTN_CD`** (`payable-summary-admin.repository.ts:142,156-159`: loại `CNSTRTN_CD` rỗng, lọc `= ANY($10::text[])`, tên từ `SH_CNSTRTN_T`) và trả `PayableSummaryAdminProjectTotal`; bản thường nhóm theo bộ phận/đối tác (`DEPT_CD` ở `payable-summary.repository.ts:379`, có RPC `DepartmentTotals/GroupRows`). Bản thường có phân trang nhóm, bản admin 1 RPC duy nhất.
10. **Lỗi:** `TENANT_REQUIRED`, `DATE_BEFORE_FISCAL_START`, lỗi normalize (`invalidPayableAdminQuery`).
11. **Test:** lõi ghi rất đầy đủ: `ar-allocation-*.spec.ts` (calc 20, fifo 12, journal 8, rows 16, snapshot 7, effective-rate 3), `debt-offset.spec.ts` 9. Báo cáo phải thu khá đủ (receivable-detail 7+22, -admin 16+5+8, by-invoice 28+14+11, summary 7, summary-admin 10). **Phải trả yếu hơn: `payable-summary` KHÔNG có spec, `payable-summary-admin` KHÔNG có spec, `payable-detail` chỉ `builder.spec` 2 test, `payable-detail-admin` `builder.spec` 2 test, `sales-summary` KHÔNG có spec**; `payables` 8+13, `payable-detail-by-invoice` 13+6+9.
12. **Thách thức:** (1) bất đối xứng test phải trả vs phải thu — cần thêm spec service cho `payable-summary(-admin)` và `sales-summary`; (2) bản admin/thường lặp `normalize`+guard ở 8+ domain — nên rút `ReportQueryBase` dùng chung; (3) test chỉ mock `EntityManager.query` nên SQL gom nhóm (CTE/GROUP BY) không được chạy thật.

---

### G5-4 Danh sách mua hàng / hóa đơn đầu vào (`purchase-list`, `purchasing-invoice-list`; legacy ACPS20150000) — Một phần
- **Mục đích:** tra cứu danh sách chứng từ mua (P30/P50) và hóa đơn đầu vào (P60), xem chi tiết, và xóa hàng loạt (màn ACPS20150000 là nơi hợp nhất các rule xóa `USP_ACPS20150000_VALIDATE_DELETE`).
- **Luồng/code chính:** service `acc-service/src/domains/purchase-list/` (3 RPC `GetPurchaseListDefaults/SearchPurchaseList/GetPurchaseListDetail`; `purchase-list-defaults.ts`, `.mappers.ts`) và `domains/purchasing-invoice-list/` (4 RPC `GetPurchasingInvoiceListDefaults/SearchPurchasingInvoiceList/GetPurchasingInvoiceListDetail/DeletePurchasingInvoiceList`); FE `acc-fe/src/features/accounting/{purchase-list,purchasing-invoice-list}/` (route `purchasing-invoice-list` tại `routes/accounting/index.tsx:275`; API `services/api/purchasingInvoiceLists.ts`); spec: `specs/005-sprint5/hoa-don-dau-vao-/danh-sach-hoa-don-dau-vao/ACPS20150000_PurchasingInvoiceList_Demo_Script.md` (chỉ có demo script, không có spec.md).
- **Bảng DB:** `AC_TAX_H_T`, `AC_PURCSALE_H_T`, `AC_TAX_PURCSALE_T`, `AC_GNR_SLIP_T`/`AC_BANH_T` (khi xóa), `AC_REL_SLIP_T`.
- **Test:** `purchasing-invoice-list.service.spec.ts` 21 `it`; `purchase-list-defaults.spec.ts` có; **`purchase-list` không có spec cho `SearchPurchaseList`/`GetPurchaseListDetail`**.
- **Lưu ý:** theo `notes/purchasing-invoice-list-delete-check-split-note.md` (note tham khảo, "không phải việc cần làm ngay"): `deletePurchasingInvoiceList` chỉ có 1 entrypoint xóa, không có RPC "check" riêng — lần gọi đầu (chưa `force`) các dòng hard-block (khóa sổ, đối trừ công nợ, FX revaluated) bị loại nhưng **các dòng hợp lệ còn lại bị xóa ngay**; chỉ nhóm soft warning (`PURCHASING_INVOICE_TAX_DECLARED`, `PURCHASE_SLIP_TAX_DECLARED`/`STOCK_ISSUED_AFTER`, `FIRMBANK_REFERENCED`, `TAX_DECLARED`) là dry-run đến khi `force:true` (FE `deleteWithForceRetry.ts`). Hệ quả: FE không thể hiện popup "Hủy/Tiếp tục" trước khi xóa như Cash Ledger (`POST /cash-ledger/check`). Cùng domain `purchasing-invoice` lại có `data.preview` (`service.ts:774`), tức màn nhập có preview nhưng màn danh sách chưa — nên đồng bộ.

---

### G5-8 Phân bổ chiết khấu/phí, thuế dòng khi dùng ở mua/bán — Một phần
- **Mục đích:** phân bổ chiết khấu header (`slip-discount-allocation.ts`, 150 dòng, port `frmDiscountDistribute` R31/R32: theo số lượng `CONVERS_QTY` hoặc theo giá trị, dòng cuối nhận phần dư), phân bổ chi phí/phí mua hàng (`slip-fee-allocation.ts`, 211 dòng, R35 có chế độ ghi tay), thuế dòng (`slip-tax.ts`, 317 dòng: `vatRateValue`, `computeVatAmt`, `buildTaxRows`, `checkTaxBalance`). Chi tiết nhóm slip-common thuộc analyst khác.
- **Dùng ở:** `purchase-slip.service.ts` (RPC `DistributeFee`, `DistributeDiscount`, `purchase-fee-allocation.repository.ts` lưu vào `AC_ADD_FEE_T`), `bank-payment`, `cash-payment`, `other-slip` (qua `slip-tax`/`slip-calc`). `service-purchase` phân bổ CPMH bằng repository riêng (`feeAllocationRepo`, 4 RPC) chứ không qua `slip-fee-allocation.ts` [suy ra từ danh sách import, chưa đối chiếu từng dòng].
- **Bán hàng:** **không có RPC `DistributeDiscount`/phân bổ trong `SalesSlipService` (10 RPC)**; spec bán hàng US11 "Phân bổ chiết khấu vào các dòng hàng" và US10 chiết khấu thương mại tổng chỉ thấy phía FE (`cktmTotalDiscount.ts`, `salesDetailRowSync.ts`) và server `sales-slip-cktm.ts` — nên phân bổ chiết khấu bán hàng là tính ở client [suy ra từ code, chưa xác minh sâu].
- **Test:** `slip-discount-allocation.spec.ts`, `slip-fee-allocation.spec.ts`, `slip-tax.spec.ts`, `purchase-fee-allocation.repository.spec.ts` (9); FE `discountDistributeBody.test.ts`, `feeAllocationGuard.test.ts`.
- **Lưu ý:** quy tắc chia theo `CONVERS_QTY` (phiếu mua/chiết khấu) khác chia theo `QTY` (phí) — dễ gây lệch nếu gom chung; hai nơi phân bổ phí (slip-common và service-purchase) có thể phân kỳ.

---

### Chưa rõ / không xác minh được trong nhóm này
- Đường dẫn proto thật của từng domain (chỉ suy từ import `@clv-factory-acc/acc-proto/gRPC/generate/index.app.acc.<x>...`), chưa mở file `.proto`.
- `plan.md` của hóa đơn đầu vào không nằm ở `specs/005-sprint5/hoa-don-dau-vao-/hoa-don-dau-vao/` (thư mục chỉ có note ACPS10250000_*); trạng thái xử lý C1/C3/I1.. của ledger SDD chưa đối chiếu với code.
- Số `it(` là đếm bằng regex, có thể lệch với `it.each`.
- SQL từng báo cáo công nợ (repository), `purchase-without-invoice.repository.ts`, `sale-order.service.ts` và FE từng báo cáo chưa mở.
- Ai ghi `AC_TAX_H_T.E_INVO_STATUS` trong hệ mới (không thấy tích hợp nhà cung cấp HĐĐT).
- Phân quyền theo menu/nút ở BFF của cả nhóm chưa kiểm tra.
- Ngân sách công cụ đã vượt ~45 lệnh; G5-4/G5-8 làm ở mức LIGHT dựa trên grep + note.

---

## 8. TSCĐ, CCDC, chi phí trả trước, xây dựng/giá thành

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú 1 dòng |
|---|---|---|---|
| G6-1 | Điều chuyển CCDC (tool-transfer) | Hoàn chỉnh (đã xác minh) — nhưng còn nợ audit log (release gate T092) | 13 RPC/15 route, ~152 test BE + 12 file test FE helper; S16 lệch legacy có công tắc |
| G6-2 | Ghi tăng / Điều chỉnh / Ghi giảm CCDC | Một phần | Điều chỉnh (60 test) và Ghi giảm (86 test) tốt; Ghi tăng chỉ 3 test BE, không test validator/create/import |
| G6-3 | Phân bổ CP CCDC / Nhóm CCDC / Sổ CCDC | Một phần | Phân bổ 73 test calc/list nhưng không test Save/Preview; nhóm CCDC và sổ gần như không test |
| G6-4 | Tài sản cố định | Một phần | Khấu hao/ghi giảm/đánh giá lại nhiều test; ghi tăng 0 test BE; nhóm/báo cáo gần như không test, không thấy spec |
| G6-5 | Chi phí trả trước | Một phần | Đủ tầng, không TODO; chỉ 27 test BE, FE phân bổ/sheet 0 test |
| G6-6 | Xây dựng & giá thành | Một phần | standard-cost đã code đủ nhưng tasks.md lỗi thời (31 task mở); cost-transfer/cost-period 0 test; circular-80 chỉ là module hỗ trợ |

---

### G6-1 Điều chuyển CCDC (tool-transfer) — Hoàn chỉnh (đã xác minh), còn nợ audit log
**Phạm vi code:**
- proto: `clt-accounting/acc-proto/src/app/acc/tool_transfer/{base,service}/v1/*.proto` (13 RPC; đối chiếu 13 `@GrpcMethod` ở controller service)
- service: `clt-accounting/acc-service/src/domains/tool-transfer/` (service 1000+ dòng, calc, validator, 14 file spec); repo `infrastructure/postgresql/repositories/tool-transfer.repository.ts`, `tool-transfer-validation.repository.ts`
- BFF: `clt-accounting/acc-bff/src/presentations/tool-transfer/tool-transfer.controller.ts` (15 route)
- FE: `clt-accounting/acc-fe/src/features/accounting/tool-transfer/` (list + editor workspace, 3 tab/picker, helpers, hooks)
- spec: `acc-spec-kit/specs/008-sprint8/cong-cu-dung-cu/dieu-chuyen-ccdc/{spec,plan,tasks,research,test-cases}.md`; legacy ACTO10200000

1. **Mục đích:** chuyển CCDC (tool) từ bộ phận đang giữ sang bộ phận nhận; giữ số lượng tồn theo bộ phận và cấu hình phân bổ chi phí (tab Phân bổ) cho CCDC sau chuyển. Phiếu không hạch toán (`saveToolTransfer`: "The slip is not journalised", service.ts:748).
2. **Yêu cầu:** spec 008 (FR-001, FR-034..045; R5, R7, R10, R14, R15, R19–R25, R28, R31, R33–R39). Bảng "Lệch parity có chủ đích" plan.md:144-159 liệt kê 14 chỗ khác legacy (UI, lọc chỉ theo ngày, R20/R21/R24 theo công ty thay vì chi nhánh `BIZ_CD=corpCode`, S16, tên bộ phận option C). Constitution IV (audit log) hoãn có chủ đích — release gate T092 (plan.md:175).
3. **Luồng:** danh sách (`ToolTransferListView`, lọc Từ ngày–Đến ngày) -> Xem -> Sửa/Thêm mới/Xóa nhiều. Mỗi lần mở phiếu gọi thêm lần tra phiếu liền kề (Trước/Sau, plan #13). Editor: header + tab dòng chuyển (`TransferLinesTab`) + tab Phân bổ (`DistributionTab`).
4. **FE:** `ToolTransferWorkspace.tsx` (gọi `useCheckSlipHasDataAfter` trước khi cho vào Sửa, dòng 118/237); `useToolTransferSave.tsx` gọi has-data-after trước validate client (dòng 195-201); `helpers/allocationForm.ts` — mỗi CCDC một form list `alloc:<toolCd>`, `pairsOfLines` (cặp công cụ–bộ phận giao), `vanishedPairs` (R15: cặp còn dòng phân bổ nhưng không còn dòng chuyển); `useToolTransferAllocations.ts:132` gọi `getToolAllocationDefault`; `deptNames.ts` + `useComDeptNames.ts` ánh xạ tên bộ phận COM.
5. **BE:** `tool-transfer.service.ts`. **Tồn kho:** `getToolStock` (328-363): bắt buộc TOOL_CD, PAST_DEPT_CD -> `repo.getMovements` -> `stockFromMovements` (calc, R10 theo `SLIP_TYPE`); `rowCount=0` -> `TOOL_NO_MOVEMENT_DATA`; `allQty<=0` -> `TOOL_FULLY_ALLOCATED`; `allAmt` = `AMT_BL` mới nhất trừ tổng `DIST_AMT` (repo:192). **S16:** hằng `EXCLUDE_EDITED_SLIP_FROM_STOCK = true` (service.ts:145), `stockExclusion()` truyền `membSlipNo` vào `getMovements` (`"ORI_SLIP_NO" <> $4`, repo:172); dùng ở `getToolStock` và nhánh sửa của `saveToolTransfer` (798-802). Legacy `TAB1_MASTER_SELECT` tính cả dòng của chính phiếu; đảo lại vì phiếu đã chuyển hết tồn không lưu lại được (`TRANS_QTY_EXCEEDS_TOTAL`). Quy về legacy: đặt `false` + đảo 2 test (lookup, edit). **R20** `hasDataAfter` (validation repo:62-137): trả về CCDC đầu tiên có phát sinh sau (phân bổ cùng tháng/sau trừ phiếu kế toán mới nhất; ghi giảm '5'/điều chuyển '3'/điều chỉnh '4' sau ngày, hoặc cùng ngày DOCU_NO lớn hơn — so DOCU_NO dạng số) — luôn loại chính phiếu đang sửa, không phụ thuộc công tắc S16. Thứ tự save: khóa kỳ (`assertNotLocked` cả ngày cũ lẫn mới) -> R20/R21 -> ô bắt buộc -> R22 tên -> trùng dòng -> tồn (`withServerStock`, `assertTotalWithinStock`) -> tỷ lệ phân bổ (R25) -> số chứng từ (phiếu sửa giữ `docu_no`/`voucherno`, R28) -> ghi. Sửa = update header + xóa/ghi lại dòng & phân bổ. **Tên bộ phận** `withServerNames` (874-893): tên CCDC bắt buộc tra `AC_TOOL_T` (bỏ tên client); bộ phận tra `AC_ORGZT_T` trước (`findDeptNames(..., false)` không fallback mã), không có thì dùng tên từ picker COM (tên không lưu DB; mở lại hiển thị mã). **Phân bổ mặc định:** `getToolAllocationDefault` (369) = cấu hình batch cao nhất `AC_TOOL_DIST_SETTING_T` + `nextBatNo` (max `BAT_NO` của setting/`AC_TOOL_DEP_USE_T`).
6. **API:** BFF GET `''`->search, `slips`->listSlips, `stock`->getToolStock, `distribution-default`->getToolAllocationDefault, `preview-voucher`, `tools`, `holder-depts`, POST `delete`->deleteToolTransfers, POST/GET `…has-data-after` (2 route 1 RPC), POST/PUT -> saveToolTransfer (2 route 1 RPC), GET `:membSlipNo`, `:membSlipNo/adjacent`, DELETE `:membSlipNo` (suy ra từ `@Get/@Post` tool-transfer.controller.ts:46-222; việc gộp 15 route -> 13 RPC là suy luận, chưa mở từng handler).
7. **Bảng:** `AC_TOOL_SLIP_H_T` (header, `SHIFT_TYPE`), `AC_TOOL_DEP_USE_T` (dòng, `SLIP_TYPE`), `AC_TOOL_DIST_SETTING_T` (phân bổ), `AC_TOOL_T`, `AC_TOOL_DIST_T`, `AC_TOOL_DIST_SLIP_H_T`, `AC_SLIP_H_T`, `AC_ORGZT_T`. `recomputeOutPreBatch` cập nhật `AC_TOOL_T.OUT_PRE` khi xóa.
8. **Quyền:** tenant từ interceptor (`this.tenant()`), khóa kỳ `assertNotLocked`; tên nhân viên từ com-service (lỗi com -> tên trống, không chặn).
9. **Quyết định:** công tắc S16; R20/R21 theo công ty; xóa nhiều dùng R20 không bypass; `recompute OUT_PRE`; không audit log.
10. **Lỗi:** `BOOK_LOCKED_DELETE` (MSG_6587), `LATER_DISPOSAL_EXISTS` (MSG_10221), `LATER_ALLOCATION_EXISTS` (MSG_10222), `TOOL_NO_MOVEMENT_DATA`, `TOOL_FULLY_ALLOCATED`, `TRANS_QTY_EXCEEDS_TOTAL`, `MASTER_DETAIL_REQUIRED`, `REQUIRED_FIELD`, `VOUCHERNO_DUPLICATE` (spec).
11. **Test:** BE ~152 `it` ở 14 file `tool-transfer*.spec.ts`: calc (12: tồn R10, AMT_QTY/OUT_AMT_BL), validator (25: R19/R23…), save (26: phiếu mới, từ chối không ghi, tỷ lệ phân bổ R25), edit (22: getToolTransfer FR-041a, sửa R28/R31, S16), delete (12: R33–R37), delete-many (13), lookup (10: getToolStock R10/R8/R9, tìm CCDC R5, bộ phận R7, S16), search (10), list-slips (5), allocation (6: R14), adjacent (5: R39), has-data-after (5: R20), controller/module spec (smoke). Repo spec: `tool-transfer.repository.spec.ts`, `tool-transfer-validation.repository.spec.ts`. FE vitest `helpers/__tests__/`: allocationForm, constants, deptNames, dirtySnapshot, distributionRules, i18nKeys, listSearch, saveBody, serverErrors, slipDetail, toolTransferValidationRules, transferCalc (12 file). Không thấy test component/E2E. tasks.md: 86 xong / 6 mở.
12. **Đề xuất:** (a) audit log chưa có, release gate T092; (b) S16 đang là deviation chờ BA xác nhận NC-6/NC-11; (c) `AC_ORGZT_T` thiếu mã bộ phận so với COM (tenant 6788 chỉ 11 dòng) nên phải fallback tên — nên đồng bộ danh mục; (d) has-data-after chạy 2 lần (client trước validate + server trong save) = 2 truy vấn nặng trên 4 bảng.


### G6-2 Ghi tăng / Điều chỉnh / Ghi giảm CCDC — Một phần (Ghi tăng: test mỏng; Điều chỉnh & Ghi giảm: đủ tầng, test logic tốt)
**Phạm vi code:**
- proto: `clt-accounting/acc-proto/src/app/acc/{tool-acquisition,tool-adjustment,tool-disposal}/`
- service: `acc-service/src/domains/tool-acquisition/` (controller 12 RPC), `tool-adjustment/` (15 RPC), `tool-disposal/` (21 `@GrpcMethod`, không phải 18 như brief); repo `repositories/tool-acquisition.repository.ts`, `tool-adjustment.repository.ts`, `tool-disposal.repository.ts`, `tool-slip-docu-no.repository.ts`
- BFF: `acc-bff/src/presentations/{tool-acquisition(12 route),tool-adjustment(16),tool-disposal(21)}/`
- FE: `acc-fe/src/features/accounting/{tool-acquisition, tool-adjustment, tool-adjustment-list, tool-disposal, tool-disposal-list}/`
- spec: Ghi tăng `acc-spec-kit/specs/005-sprint5/cong-cu-dung-cu/ghi-tang-ccdc/` (spec, test-cases, legacy-analysis; **không có plan/tasks**); Điều chỉnh `008-sprint8/cong-cu-dung-cu/dieu-chinh-ccdc/` (spec, test-cases, user-flow; không plan/tasks) + `danh-sach-dieu-chinh-ccdc`; Ghi giảm `dieu-chinh-ccdc/ghi-giam-ccdc` + `danh-sach-ghi-giam-ccdc`. Legacy: ACTO10100000 (ghi tăng), ACTO10250000 (điều chỉnh).

1. **Mục đích:** Ghi tăng = khai báo CCDC mới (mỗi CCDC một phiếu `AC_TOOL_SLIP_H_T` + `AC_TOOL_DIST_T`, cấu hình phân bổ, nhập Excel/hàng loạt, tham chiếu phiếu mua). Điều chỉnh (SHIFT_TYPE '4') = đổi giá trị/thời gian phân bổ còn lại của CCDC đã có. Ghi giảm (SHIFT_TYPE '5') = ngừng sử dụng CCDC theo bộ phận. Cả 3 dùng chung họ bảng `AC_TOOL_*` và chung nguyên tắc "phát sinh sau" (R20/R21).
2. **Yêu cầu:** spec 005/008 (R20, R21, R42 ở điều chỉnh; R9b, R18–R22 ở ghi giảm — tên rule xuất hiện trong chú thích code). Không đọc spec đầy đủ (ngân sách); [Giả định] FR chi tiết nằm trong spec.md từng thư mục.
3. **Luồng:** Ghi tăng: màn đơn `tool-acquisition/index.tsx` với `AcquisitionDrawer`, `MassAcquisitionModal`, `ReferenceSlipPickerModal`, thư mục `import/`. Điều chỉnh/Ghi giảm: danh sách (`tool-adjustment-list`, `tool-disposal-list`) -> chi tiết (`tool-adjustment`, `tool-disposal`) theo flow Xem/Thêm/Sửa.
4. **FE:** có test ở cả 5 thư mục (tool-acquisition 2 file: `toolAcquisitionImportTransform.test.ts`, `saveIssues.test.ts`; tool-adjustment 3: adjustmentCalc, dirtySnapshot, editBlock; tool-adjustment-list 6; tool-disposal 4; tool-disposal-list 8).
5. **BE — khác nhau giữa 3 màn:** 
   - Ghi tăng: `persistCreate` (tool-acquisition.service.ts:304) kiểm trùng `TOOL_CD_DUP`, `repo.getNextDocuNo`, `resolveVoucherNo`, `distributeAllocationAmts`, `repo.insertAll`; sửa khi CCDC đã có giao dịch phát sinh chỉ lưu được số chứng từ (spec test dòng 58); xóa nhiều chặn bằng `MSG_10221`; có `preview` không xóa. Có `tool-acquisition-import.service.ts` (ValidateToolAcquisitionImport/ImportToolAcquisition).
   - Điều chỉnh: `saveToolAdjustment` (395-445): header+`validateNoDuplicateTools`, `MASTER_DETAIL_REQUIRED` khi không có dòng đổi (legacy 1:1 COMM_091), `assertNotLocked` với **`bizCd` từ header** (khác điều chuyển dùng corpCode), `assertNoLaterActivity`, `resolveVoucherNo`, `writeSlip` (ghi `AC_TOOL_SLIP_H_T`, `AC_TOOL_DIST_T`, `AC_REL_SLIP_T` hai chiều) rồi `writeHistory` (snapshot trước/sau — dạng nhật ký). DOCU_NO = MAX+1 (`findMaxDocuNo`), không khóa. Có `ValidateToolAdjustmentEdit` + `CheckToolAdjustmentHasDataAfter` cho nút Sửa.
   - Ghi giảm: `save` (tool-disposal.service.ts:~800-1013) phức tạp nhất: thứ tự khóa advisory (docu_no công ty -> voucher -> các tool tăng dần), `hasDataAfter` ('5'), `UNALLOCATED_DISPOSAL_EXISTS`, `TOOL_CODE_DUPLICATED`, `checkRows`; **pending-cell** (`tool-disposal-pending-cell.ts`): ô TOOL_CD/PAST_DEPT_CD đang gõ dở khi bấm Lưu được tra lại phía server (outcome FILLED/CLEARED_*/FAILED, warnings DEPLETED/NO_DATA); số chứng từ trùng trả `revalidationToken` ký (signToken/verifyToken, hết hạn -> `REVALIDATION_EXPIRED`) để FE xác nhận rồi lưu tiếp, thay vì lỗi `VOUCHERNO_DUPLICATE` như điều chuyển; thêm `RenumberToolDisposalVoucherNo`/`UpdateToolDisposalVoucherCounter` (vòng GenVoucherNoAuto, MSG_80038). Xóa nhiều giới hạn bởi `MAX_DELETE_SLIPS` đồng bộ với BFF dto.
6. **Khuôn chung với điều chuyển:** cùng `slip-common` (`resolveVoucherNo`, `assertNotLocked`), cùng R20/R21 "phát sinh sau", cùng nhóm RPC search/get/save|create+update/delete/delete-many/preview-voucher/has-data-after. Khác: điều chuyển theo `corpCode`, điều chỉnh theo `bizCd`, ghi giảm có khóa advisory + token; điều chuyển/điều chỉnh gộp Save (1 RPC) còn ghi tăng/ghi giảm tách Create/Update; chỉ điều chuyển có công tắc S16 và phân bổ theo bộ phận.
7. **Bảng:** `AC_TOOL_SLIP_H_T`, `AC_TOOL_DIST_T`, `AC_TOOL_T`, `AC_TOOL_DEP_USE_T`, `AC_TOOL_DIST_SETTING_T`, `AC_TOOL_DIST_SLIP_H_T`, `AC_TOOL_PART_T`, `AC_TOOL_TP_T`, `AC_ASSET_TOOL_DOCU_T`, `AC_REL_SLIP_T`, `AC_GNR_SLIP_T`, `AC_PURCSALE_H_T`/`AC_ITM_PURCSALE_T` (tham chiếu mua hàng). Không phát hiện sinh bút toán `AC_SLIP_H_T` trong 3 service (grep `journal` = 0) — đúng với việc hạch toán nằm ở bước Phân bổ CP CCDC [suy ra từ code].
8. **Quyền/khóa kỳ:** `assertNotLocked` (điều chỉnh, điều chuyển); ghi giảm kiểm khóa kỳ qua R21 `MSG_6587`.
9. **Quyết định:** advisory lock + `MAX_DELETE_SLIPS` (ghi giảm); signed token thay vì lưu state (ghi giảm); legacy 1:1 cho COMM_091 (điều chỉnh); ghi tăng `getNextDocuNo` chưa loại SHIFT_TYPE '6' (plan điều chuyển #10 quyết sửa hàm dùng chung — chưa kiểm hàm đã sửa chưa).
10. **Lỗi:** `TOOL_CD_DUP`, `MSG_10221` (LATER_DISPOSAL_EXISTS), `MSG_6587` (BOOK_LOCKED_DELETE), `MSG_10304`, `MSG_10033`, `MSG_10550`, `UNALLOCATED_DISPOSAL_EXISTS`, `TOOL_CODE_DUPLICATED`, `REVALIDATION_EXPIRED`, `MASTER_DETAIL_REQUIRED`.
11. **Test BE:** tool-acquisition **chỉ 3 test** (`tool-acquisition.service.spec.ts`: update chỉ số chứng từ, delete+preview), không test cho `tool-acquisition.validator.ts`, create, import. tool-adjustment: calc 15, validator 11, delete-many 9, edit-check 7, list 10 + repository.spec 8 = 60. tool-disposal: calc 27, pending-cell 9, delete-many 23, list-slips 13, service 7 + repository.spec 7 = 86. Không có test cho `save` điều chỉnh (end-to-end) — chỉ calc/validator [chưa mở file để xác nhận hết phạm vi].
12. **Đề xuất:** (a) bổ sung test cho `persistCreate`/validator/import của Ghi tăng — màn quan trọng nhất của họ CCDC mà ít test nhất; (b) hợp nhất 3 cách xử lý trùng số chứng từ (lỗi / token / loop); (c) thống nhất `bizCd` vs `corpCode`; (d) chưa có spec chi tiết cho tool-acquisition kiểu plan/tasks.

### G6-3 Phân bổ chi phí CCDC / Nhóm CCDC / Sổ theo dõi CCDC — Một phần (phân bổ: đủ tầng, test calc tốt; nhóm CCDC & sổ: ít/không test)
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/{tool-cost-allocation,tool-category,tool-statement}/`
- service: `acc-service/src/domains/tool-cost-allocation/` (12 RPC), `tool-category/` (3 RPC), `tool-statement/` (4 RPC); repo `tool-cost-allocation-{slip-header,tool,tool-dist,validation}.repository.ts`, `tool-category.repository.ts`, `tool-statement.repository.ts`, `tool-book.repository.ts`
- BFF: `acc-bff/src/presentations/{tool-cost-allocation(13 route),tool-category(3),tool-statement(4)}/`
- FE: `acc-fe/src/features/accounting/{tool-cost-allocation, tool-cost-allocation-list, tool-categories, tool-book, tool-statement}/`
- spec: `acc-spec-kit/specs/005-sprint5/cong-cu-dung-cu/phan-bo-ccdc/` (spec, test-cases, NghiepVu, Migration_Plan — không plan/tasks) + `danh-sach-phan-bo-chi-phi-ccdc`; `008-sprint8/bao-cao-cong-cu-dung-cu/so-theo-doi-cong-cu-dung-cu/` (spec, test-cases, legacy-analysis); nhóm CCDC không có spec riêng trong các thư mục đã liệt kê [Chưa xác minh]. Legacy: ACTO10150000 (phân bổ), ACMA10430000 (nhóm CCDC).

1. **Mục đích:** Phân bổ CP CCDC là bước **hạch toán**: tính chi phí phân bổ tháng của từng CCDC (`AC_TOOL_DIST_T`, kỳ `depreYm`) và sinh phiếu kế toán `AC_SLIP_H_T` + dòng bút toán. Nhóm CCDC: danh mục 2 cấp `AC_TOOL_TP_T`. Sổ CCDC: báo cáo theo dõi (master/detail + "tool book" theo bộ phận).
2. **Yêu cầu:** spec 005/008 (chưa đọc FR chi tiết; ngân sách). Quy tắc suy từ code cho phân bổ: mã lỗi `INVALID_DEPRE_YM`, `SLIP_DT_MISMATCHES_PERIOD`, `PERIOD_ALREADY_ALLOCATED`, `HAS_DATA_AFTER`, MSG_10221/10222/6587.
3. **Luồng:** list `tool-cost-allocation-list` (dùng khuôn RPC list: `ListToolCostAllocationVouchers` + `GetToolCostAllocationVoucherDetail` + `DeleteToolCostAllocations`) -> chi tiết `tool-cost-allocation` với `PreviewToolDistribution` (tính trước, chưa ghi) rồi Save. Nhóm CCDC: màn danh mục (`tool-categories`). Sổ: `tool-book`, `tool-statement`.
4. **FE:** test: tool-cost-allocation 2 file, list 1 file, tool-statement 2 file, **tool-categories 0, tool-book 0**.
5. **BE:** `saveToolCostAllocation` (service.ts:613) thứ tự: header + `MASTER_DETAIL_REQUIRED` (cần cả toolLines và journalLines) -> kiểm ngày/`depreYm` `^\d{6}$`, `slipDt` cùng tháng -> `assertNotLocked(bizCd, slipDt)` + `assertInOpenPeriod` (chú thích: legacy không có guard này, thêm như bất biến chung) -> khóa advisory theo (bizCd, depreYm) (cả scope cũ khi sửa, `resolveLockScopes`) -> `checkPeriodAllocated` -> `validationRepo.hasDataAfter` từng CCDC -> ... -> `resolveVoucherNo` (964) -> `slipHeaderRepo.insert/update` (995/999) -> `journalLineRepo.replaceForSlip` (1170) ghi bút toán `AC_GNR_SLIP_T` [tên bảng journal do repo; suy ra]. Xóa: `deleteAllocationSlips` -> `journalLineRepo.deleteForSlips`, `deleteHeaderRows`, ghi audit snapshot (1430-1451). `ToolCostAllocationVoucherRuleSource` gắn quy tắc số chứng từ; `pivotToolDetails` gom dòng chi tiết thành dòng bút toán; tên TK/bộ phận/ĐTCP/công trình tra lại (`resolveJournalNames`). Tính tiền dùng decimal.js (`tool-cost-allocation-calc.ts`). Nhóm CCDC: `saveToolCategories` kiểm `CODE_REQUIRED/TOO_LONG`, `LEVEL_INVALID`, cha chỉ hợp lệ ở cấp 2 (`PARENT_*`), `DUPLICATE_CODE`, khóa đổi cha/`USE_YN` khi có con hoặc đã dùng (`USE_STATUS_LOCKED_HAS_CHILDREN`, `isReferenced`). Sổ: `statementTotals` cộng bằng Decimal; SQL tính `period_bl = PERIOD - PRE_PERIOD`, `number_increased/quantity_reduced` theo `AC_TOOL_DEP_USE_T` (tool-statement.repository.ts:375-456).
6. **API:** BFF 13 route phân bổ -> 12 RPC (một RPC có 2 route [suy ra]); `SearchToolCostAllocation`, `GetToolCostAllocation`, `PreviewToolDistribution`, `SaveToolCostAllocation`, `DeleteToolCostAllocation(s)`, `ListToolCostAllocationVouchers`, `...VoucherDetail`, `...ReferenceSlips`, `...VoucherCategories`, `...HasDataAfter`, `PreviewNextVoucher`. Nhóm: Get/Save/Delete. Sổ: `SearchToolStatementMaster`, `GetToolStatementDetail`, `SearchToolBook`, `GetToolBookOptions`.
7. **Bảng:** phân bổ: `AC_TOOL_DIST_SLIP_H_T` (25 lần dùng), `AC_SLIP_H_T`, `AC_TOOL_SLIP_H_T`, `AC_TOOL_DIST_T`, `AC_TOOL_T`, `AC_TOOL_DIST_SLIP_T`, `AC_TOOL_DEP_USE_T`, `AC_TOOL_DIST_SETTING_T`, `AC_ORGZT_T`; nhóm: `AC_TOOL_TP_T`; sổ: `AC_TOOL_SLIP_H_T`, `AC_TOOL_DIST_T`, `AC_TOOL_T`, `AC_TOOL_DEP_USE_T`, `AC_SLIP_H_T`.
8. **Quyền/khóa:** khóa kỳ + kỳ mở + advisory lock theo kỳ phân bổ.
9. **Quyết định:** `PreviewToolDistribution` tách khỏi Save; khuôn list (list voucher + detail + delete-many) dùng chung họ khấu hao; gom thêm `assertInOpenPeriod` vượt legacy.
10. **Lỗi:** như mục 5; nhóm CCDC có bộ mã `TOOL_CATEGORY.*`.
11. **Test BE:** calc 43, delete-rule 9, voucher-list.service 17, voucher.mapper 4 (= 73, ở `tool-cost-allocation/*.spec.ts`); tool-statement: adjustment 3, totals 2, `tool-book-paging.spec.ts` 1; **tool-category không có test**; **không có test cho `saveToolCostAllocation`/`previewToolDistribution` ở cấp service** (không thấy spec tương ứng; [chưa tìm test ở nơi khác như e2e]).
12. **Đề xuất:** (a) viết test cho Save/Preview phân bổ — đường tạo bút toán là rủi ro cao nhất; (b) test cho tool-category (khóa cha/USE_YN) và `tool-book`; (c) `tool-statement`/`tool-book` chưa có test FE.

### G6-4 Tài sản cố định (ghi tăng, khấu hao, ghi giảm, đánh giá lại, nhóm, báo cáo) — Một phần (khấu hao/ghi giảm/đánh giá lại: nhiều test; ghi tăng: KHÔNG có test BE; nhóm & báo cáo: test rất mỏng)
**Phạm vi code:**
- proto: `acc-proto/src/app/acc/fixed-asset-*/`
- service: `acc-service/src/domains/fixed-asset-{acquisition(11 RPC),depreciation(10),disposal(12),revaluation(10),category(3),statement(2)}/`; repo `infrastructure/postgresql/repositories/fixed-asset-*.repository.ts`
- BFF: `acc-bff/src/presentations/fixed-asset-*/` (số route: acquisition 11, category 3, depreciation 11, disposal 14, revaluation 10, statement 2)
- FE: `acc-fe/src/features/accounting/{fixed-asset-acquisition, fixed-asset-categories, fixed-asset-depreciation-list, fixed-asset-disposal-list, fixed-asset-revaluation, fixed-asset-statement}/`
- spec: ghi tăng `acc-spec-kit/specs/004-sprint4/tai-san-co-dinh/ghi-tang-tscd/` (spec, test-cases, legacy-analysis, mockup; không plan/tasks); khấu hao `005-sprint5/tai-san-co-dinh/khau-hao-tscd/` (tasks: 61 xong/14 mở) và `ds-khau-hao-tscd/` (52/2); ghi giảm `007-sprint7/tai-san-co-dinh/ds-ghi-giam-tscd/` (spec, test-cases, legacy-analysis; code trích `plan.md § 4` nhưng thư mục đã liệt kê không có plan.md); đánh giá lại `007-sprint7/tscd/danh-gia-lai-tscd/` (spec, plan, tasks, contracts, data-model); nhóm TSCĐ và báo cáo TSCĐ: không tìm thấy thư mục spec [Chưa xác minh]. Legacy: ACFA10150000 (khấu hao), ACFA10300000/ACFA20350000 (ghi giảm), ACFA10200000 (đánh giá lại).

1. **Mục đích:** vòng đời TSCĐ: ghi tăng (`AC_ASSETM_T`, `AC_MDEPRE_T`, `AC_DEPREB_T`), khấu hao tháng (phiếu `AC_SLIP_H_T` + `AC_DEPRE_DIST_T` + bút toán `AC_GNR_SLIP_T`), ghi giảm (`AC_ASMOVE_T`, sinh bút toán), đánh giá lại (đổi nguyên giá/thời gian dùng), nhóm TSCĐ (`AC_ASSET_TP_T`), báo cáo.
2. **Yêu cầu:** legacy-analysis từng màn; code trích R5–R9, R17, R22, R23, R43, R44 (khấu hao), RD7/RD10/RD14 và R8 (ghi giảm), R11–R16, R19, R35 (đánh giá lại). Quyết định lệch legacy có ghi ngày (R17 2026-09-28, R22/R44 2026-09-24).
3. **Luồng:** ghi tăng: màn đơn + import Excel (`fixed-asset-acquisition/import`); khấu hao/ghi giảm/đánh giá lại: danh sách -> chi tiết; khấu hao: "Lấy dữ liệu" (`PreviewFixedAssetDepreciation`) -> tab Phân bổ (master-detail) -> Lưu (editor tham chiếu của rule save-validation-ux).
4. **FE:** file test: acquisition 2 (một là import transform), categories 0, depreciation-list 7, disposal-list 7, revaluation 6, statement 1. `revaluationCalc.ts` ở FE là bản sao công thức server để cập nhật khi gõ; server tính lại khi Lưu.
5. **BE — công thức khấu hao đúng như code:**
   - Ghi tăng (`fixed-asset-acquisition/depreciation.ts`, `calcAmounts` dòng 51-70): `timeUse = depreCt>0 ? depreCt : 1`; `mdepreRt = 100/timeUse`, `ydepreRt = mdepreRt*12`; nếu `calcTp==='2'`: `mdepreRt = 100/(timeUse*12)`, `ydepreRt = 100/timeUse`; tỷ lệ làm tròn theo `ratioScale` (0-4 chữ số); `mdepreAmt = round(reassetAmt/retimeUse)` (retimeUse<=0 thì dùng 1), `ydepreAmt = round(reassetAmt/retimeUse*12)`; `lawMdepreAmt = round(lawReassetAmt/retimeUse)` khi `lawDepreCalYn==='1'`. Lịch `buildDepreciationSchedule` (dòng 85+): `depreYn==='0'` thì `DEPRE_STOPPED`; ngày tăng khác 1: tháng đầu = `mdepreAmt/daysInMonth*(daysInMonth-day+1)`; ngày = 1 và đã khấu hao trước (`depreAcAmt>0`) bắt buộc `depreStartYm` hợp lệ (`DEPRE_START_INVALID`); số tháng = `ceil(retimeUse)`.
   - Khấu hao tháng (`fixed-asset-depreciation-calc.ts`, port `USP_ACFA10150000_TAB1_DETAIL_SELECT`): `rawMonthlyDepreciation` 10 nhánh (R5), chỉ so MONTH() bỏ qua năm như SP: không có `shiftDt`: nhánh 7/8 `min(reasset, mdepre)` khi tháng khấu hao cuối khác tháng kỳ; nhánh 9 tháng đầu lẻ ngày `round(mdepre/dim*(dim-day+1))`; nhánh 10 `reasset<mdepre ? reasset : mdepre`; có `shiftDt` (nhánh 1-6) dùng `prevMdepre` theo số ngày (nhánh 4: `prevMdepre/dim(shift)*(dayShift-dayCal)`; nhánh 6: `prevMdepre*monthsBetween + prevMdepre/dim*(dayShift-1)`). `computeDepreciation`: giữ tài sản khi `(chưa thanh lý && raw>remaining && remaining>0) || (raw>0 && (!notDisposed || raw<=remaining))`; R6 nếu `lawDepreCalYn==='1'` phần hợp lý = `lawMdepreAmt`; R8 chặn `mdepre = remaining` khi `raw>remaining`; R7 `unresnblCost = mdepre - resnblCost`. `allocate` (R17): `AMT = round(mdepre*DIST_RT/100)` từng dòng (lệch legacy có chủ đích: legacy dùng số chưa chặn nên vượt ở kỳ cuối), R9 thêm dòng phần không hợp lý; `groupJournal` (R22) nhóm theo (TK Nợ, TK Có, BP, ĐTCP, KMCP, công trình, cờ) và cộng các dòng đã làm tròn nên sổ khớp bảng phân bổ từng đồng. R43 `MDEPRE_SAVE` cập nhật `DEPRE_AC_AMT`/`REASSET_AMT` kỳ mới.
   - Save khấu hao (`saveFixedAssetDepreciation`, service.ts:280): `assertNotLocked` + `assertInOpenPeriod`, `PERIOD_INVALID`, `NO_ALLOCATION_LINES`, `ROW_DELETED`.
   - Ghi giảm (`fixed-asset-disposal-calc.ts`): cố ý giữ ngữ nghĩa SQL Server (DATEDIFF MONTH bỏ ngày, ROUND half away from zero, Decimal precision 60 mô phỏng DECIMAL(21,6)/INT, thiếu `AC_DEPREB_T` thì hiện 0); RPC `GenerateFixedAssetDisposalJournal` (RD10), `PreviewFixedAssetDisposalAsset` (RD7 khấu hao lũy kế đến ngày phiếu), `NextFixedAssetDisposalVoucherNo`, `CheckEditFixedAssetDisposal`.
   - Đánh giá lại (`fixed-asset-revaluation-calc.ts`): R11-R16 (R15/R16 theo `LAW_REASSET_AMT`/`LAW_MDEPRE_AMT` bản mới nhất), server luôn tính lại không tin số dẫn xuất của client; có `CheckEditFixedAssetRevaluation`.
6. **API:** BFF presentations/fixed-asset-* -> RPC cùng tên. Khấu hao: Preview/Get/Save/Delete/Search + list slip/detail; ghi giảm: `ListFixedAssetDisposalSlips/AssetLines/JournalLines`, `BulkDelete`, `Get`, `ListAssets`, `PreviewAsset`, `GenerateJournal`, `Save`, `CheckEdit`, `Delete`, `NextVoucherNo`; đánh giá lại: `ListSlips`, `ListAssets`, `Get`, `Save`, `CheckEdit` (+5 RPC khác chưa liệt kê tên).
7. **Bảng:** `AC_ASSETM_T`, `AC_MDEPRE_T`, `AC_DEPREB_T`, `AC_DEPRE_DIST_T`, `AC_DEPRE_DISTIN_T`, `AC_ASMOVE_T`, `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_ASSET_TP_T`, `AC_ASSET_TOOL_DOCU_T`, `AC_PT_INCL_T`, `AC_ACC_SBJ_T`, `AC_ORGZT_T`, `AC_MEMB_T`. Báo cáo đọc `AC_ASSETM_T`, `AC_MDEPRE_T`, `AC_DEPREB_T`, `AC_ASMOVE_T`, `AC_SLIP_H_T`, `AC_ORGZT_T`.
8. **Quyền/khóa:** `assertNotLocked`, `assertInOpenPeriod` (khấu hao).
9. **Quyết định:** làm tròn một lần ở dòng phân bổ (R44); mô phỏng số học SQL Server (ghi giảm); server là nguồn tính (đánh giá lại).
10. **Lỗi:** ghi tăng `ASSET_NM_REQUIRED`, `ADD_DT_REQUIRED`, `ASSET_TP_REQUIRED`, `USE_DEPT_REQUIRED`, `BASE_AMT_INVALID`, `DEPRE_CAL_AMT_INVALID`, `DEPRE_STOPPED`, `DEPRE_START_INVALID`; khấu hao `PERIOD_INVALID`, `NO_ALLOCATION_LINES`, `ROW_DELETED`, `INVALID_DATE`; nhóm `FIXED_ASSET_CATEGORY.*` (`LEVEL_INVALID`, `CODE_REQUIRED`, `CODE_TOO_LONG`...).
11. **Test BE:** khấu hao calc 42 + rules 31 + service 16 + repo 2; ghi giảm calc 41 + rules 21 + service 56; đánh giá lại calc 24 + mappers 8 + service 58; statement repo 1. **fixed-asset-acquisition: 0 spec BE** (thư mục domain không có `*.spec.ts`; grep `calcAmounts|buildDepreciationSchedule|FixedAssetAcquisitionService` trong mọi spec của acc-service rỗng; chỉ có `test/app.e2e-spec.ts` chung). **fixed-asset-category và fixed-asset-statement service: không có spec.**
12. **Đề xuất:** (a) test cho `calcAmounts`/`buildDepreciationSchedule`/validator ghi tăng (ưu tiên cao, công thức gốc của mọi kỳ khấu hao); (b) ghi tăng dùng `Math.round` số thực còn khấu hao/ghi giảm dùng `Decimal` — nguy cơ lệch làm tròn [suy ra từ code]; (c) khấu hao còn 14 task mở; (d) thiếu spec cho nhóm/báo cáo TSCĐ.

### G6-5 Chi phí trả trước (prepaid-expense, -allocation, -allocation-sheet, FE allocation-execute) — Một phần (đủ tầng, test mỏng)
- **Trạng thái:** Một phần theo tiêu chí nghiêm (test thưa: service chính 3 test, FE allocation/sheet 0) nhưng đủ tầng FE->BFF->proto->service->SQL, không có TODO/FIXME trong 3 domain.
- **Mục đích:** khai báo CP trả trước (`AC_PRE_EXPEN_T`, lịch `AC_PRE_EXPEN_DIST_T`/`_D_T`, định khoản `AC_PRE_EXPEN_ACCOUNTING_ENTRY`); chạy phân bổ hàng tháng (tạo phiếu `AC_SLIP_H_T` + bút toán `AC_GNR_SLIP_T`); bảng phân bổ (báo cáo).
- **Luồng/Code chính:** service `acc-service/src/domains/prepaid-expense/` (7 RPC: Search/Get/Save/Delete, `SearchReferenceVouchers`, `ValidatePrepaidExpenseImport`, `ImportPrepaidExpense`; có `prepaid-expense-tracking.ts` theo dõi), `prepaid-expense-allocation/` (7 `@GrpcMethod`; save tại service.ts ~547-600: `CNT_YM_REQUIRED`, `NOTHING_TICKED` FR-013, `JOURNAL_LINES_REQUIRED` FR-018, `BALANCE_NOT_POSITIVE`/`AMT_EXCEEDS_BALANCE` FR-014, trùng nguồn `DUPLICATE_SOURCE_REQUIRED` FR-026; xóa gọi `journalLineRepo.deleteForSlip`; số chứng từ `VOUCHERNO_OVER_SYSTEM_VALUE`/`VOUCHERNO_OUT_OF_RANGE`), `prepaid-expense-allocation-sheet/` (1 RPC, đọc). Làm tròn (`prepaid-expense-allocation-calc.ts`, BA chốt 2026-09-30): mọi dòng trừ dòng cuối làm tròn theo tỷ lệ, dòng cuối = phần còn lại để tổng khớp — thay thế cơ chế hai công thức độc lập + đối soát của legacy ACTA10450000. BFF `acc-bff/src/presentations/prepaid-expense*` (8/7/1 route); FE `acc-fe/src/features/accounting/{prepaid-expense, prepaid-expense-allocation, prepaid-expense-allocation-execute, prepaid-expense-allocation-sheet}`. Spec: `acc-spec-kit/specs/005-sprint5/tong-hop/{khai-bao-chi-phi-tra-truoc, phan-bo-chi-phi-tra-truoc, danh-sach-phan-bo-chi-phi-tra-truoc}` và `005-sprint5/bao-cao-quan-ly/bang-phan-bo-chi-phi-tra-truoc` (chưa đọc nội dung).
- **Bảng DB:** `AC_PRE_EXPEN_T`, `AC_PRE_EXPEN_DIST_T`, `AC_PRE_EXPEN_DIST_D_T`, `AC_PRE_EXPEN_ACCOUNTING_ENTRY`, `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_ACC_SBJ_T`, `AC_BOOK_LOCKED_H_T`/`_D_T` (kiểm khóa kỳ).
- **Test:** BE: tracking 11, prepaid-expense.service 3, allocation-calc 10, allocation.service 2, allocation-sheet.service 1 (= 27). FE: prepaid-expense 3 file, allocation-execute 1, allocation 0, allocation-sheet 0.
- **Lưu ý:** logic ghi bút toán/xóa phiếu phân bổ gần như chưa có test service (2 test); đường Import chưa có test riêng.


### G6-6 Xây dựng & giá thành (construction-inspection, -cost-transfer, -common-cost-allocation, standard-cost-construction, cost-period, circular-80) — Một phần (mỗi domain đủ tầng; test không đều; tasks.md của standard-cost lỗi thời so với code)
- **Trạng thái từng domain:**
  - `construction-inspection` (nghiệm thu công trình): Hoàn chỉnh về tầng; 5 RPC (`Search/Get/CheckLaterPeriodData/Save/Delete`), 7 route BFF, test service 40, FE 4 file test. Bảng `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_PRDNO_T`, `AC_CMMN_COST_ALCT_T`, `AC_MNGSUM_T`, `AC_ACC_SBJ_T`. Spec `acc-spec-kit/specs/006-sprint6/gia-thanh/cong-trinh-nghiem-thu/` (đủ spec/plan/tasks/contracts/data-model — chưa đối chiếu tasks).
  - `construction-cost-transfer` (kết chuyển chi phí công trình): đủ tầng, 2 RPC (`GetConstructionCostTransfer`, `SaveConstructionCostTransfer`), 6 route BFF, nhận `bizCd` phải là `corpCode` của tenant (service.ts:128); `ROUND` half-away-from-zero như SQL Server; gộp nguồn A (TK 62x có công trình) và nguồn B (chi phí chung) theo FR-004; mỗi kỳ chỉ một phiếu. **Không có `*.spec.ts` BE**; FE 2 file test. Bảng `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_CMMN_COST_ALCT_T`, `AC_CLS_ACCT_T`. Spec `006-sprint6/gia-thanh/cong-trinh-ket-chuyen-chi-phi/`.
  - `construction-common-cost-allocation` (phân bổ chi phí chung công trình): 9 RPC (`GetWorkspace`, `GetPeriodConfigPreview`, `CalculateAllocation`, `SaveAllocation`, `GetDeleteWarning`, `DeleteAllocation`, `GetAllocationImportReference`, `ValidateAllocationImport`, `ImportAllocations`), 9 route BFF. Công thức port bug-for-bug từ `USP_ACCO10701000_COST_DISTRIBUTE_CONSTRUCTION_SAVE` (+ biến thể KMCP `ACCO20701000`): `rate = ROUND(basis/Σbasis, 4)`, `amount = ROUND(account amount × rate đã làm tròn, 0)`, người nhận có mã lớn nhất hấp thụ phần dư tỷ lệ và tiền (D6); Σbasis = 0 thì mọi tỷ lệ/tiền = 0 (D5); cho phép basis âm (D17). Test: calc 30 + import.rules 17 (không có spec service); FE 1 file. Spec `006-sprint6/gia-thanh/cong-trinh-phan-bo-chi-phi-chung/` (+ `enhance-phan-bo-chi-phi`). Bảng do repo (không có file repo tên domain ở `repositories/`; [chưa xác định bảng]).
  - `standard-cost-construction` (giá thành tiêu chuẩn/định mức công trình): **đã triển khai đủ 3 user story + import Excel** — service (5 `@GrpcMethod`), repo `standard-cost-construction.repository.ts` (`findList`, `findExistingCodes`, `upsertMany` = `INSERT ... ON CONFLICT ("MEMB_BUSNPERS_NO","CORP_CODE","BIZ_CD","CNSTRTN_CD") DO UPDATE`, `findCatalogCodes`, `deleteOne`; bảng `MF_STND_CST_CNSTRTN_AMT`, `SH_CNSTRTN_T`), BFF 5 route (`GET`, `POST`, `POST import-excel/validate`, `POST import-excel/save`, `DELETE :cnstrtnCd`), FE `acc-fe/src/features/accounting/standard-cost-construction/` (index, columns, `ConstructionSelectModal`, helpers, `components/import`), route `routes/accounting/index.tsx:248`. Test: BE service 8 + import 13 + repository.spec 11; FE 2 file (helpers, import). **So tasks.md với code:** `tasks.md` còn 31 `[ ]` / 18 `[x]` — các task US1–US3 như T008–T010 (api/hook/index.tsx), T016–T018 (tìm kiếm), T021–T029 (upsert, save), T031–T036 (xóa, `isUsedInCommonCostAllocation`) vẫn chưa tích dù file/hàm tương ứng đã có trong code (vd `upsertMany`, `deleteOne`, `standardCostConstructions.ts`) => tasks.md không được cập nhật theo tiến độ; phần thực sự có thể còn mở là Polish T037–T041 (i18n đủ en/ko/vi, rà soát, chạy quickstart trên stack dev) và T049 (kịch bản quickstart 6–7 của import) — [Giả định, chưa chạy quickstart]. `isUsedInCommonCostAllocation` (kiểm xóa khi đang dùng ở phân bổ chung) chưa grep thấy trong danh sách hàm repo (chỉ `deleteOne`) — cần xác minh logic chặn xóa FR-015 nằm ở service hay repo.
  - `cost-period` (kỳ tính giá thành): 3 RPC (`ListCostPeriods`, `SaveCostPeriods`, `DeleteCostPeriod`), 3 route BFF, bảng `AC_CMMN_COST_T` (+ `AC_SLIP_H_T` để kiểm xóa kỳ đã có phiếu); kiểm: `INVALID_COST_CALC_TP`, `INVALID_DATE`, From > To lỗi riêng (D34), chồng kỳ kể cả kỳ bao nhau bị từ chối (D33, MSG_10231). Không có spec BE, FE không có test.
  - `circular-80`: **không phải tính năng người dùng**. `acc-service/src/domains/circular-80/circular-80.module.ts` là module hỗ trợ chỉ-đọc không controller/service; bọc `Circular80Repository` trên 3 bảng kê khai theo Thông tư 80 (entity `invst-prj-acv-circular-80`, `prj-acv-rpt-circular-80`, `prj-taxbil-circular-80`); `investment-project` import để kiểm có tờ khai Thông tư 80 hay chưa trước khi Lưu/Xóa (R9/R13/R14). Các màn kê khai (ACTX20150000, ACTX10200000) chưa được migrate (theo chú thích module). Trạng thái: Chỉ có kế hoạch cho màn kê khai; module hỗ trợ hoàn chỉnh.
- **Bảng DB chung:** `AC_SLIP_H_T`, `AC_GNR_SLIP_T`, `AC_CMMN_COST_ALCT_T`, `AC_CMMN_COST_T`, `AC_CLS_ACCT_T`, `AC_PRDNO_T`, `AC_MNGSUM_T`, `MF_STND_CST_CNSTRTN_AMT`, `SH_CNSTRTN_T`.
- **Test tổng:** inspection 40; common-cost calc 30 + import 17; standard-cost 8 + 13 + repo 11; cost-transfer 0; cost-period 0.
- **Điểm cần lưu ý:** (1) construction-cost-transfer và cost-period không có test BE; (2) tasks.md của standard-cost cần được cập nhật/hoặc chạy `speckit-converge`; (3) common-cost-allocation không có test service/Save dù là tính năng phức tạp; (4) circular-80 là chỗ trống về màn kê khai.

---

### Chưa rõ / không xác minh được trong nhóm này
1. **Nhóm CCDC, nhóm/báo cáo TSCĐ:** không tìm thấy thư mục spec trong `acc-spec-kit/specs` theo từ khóa đã dò (chỉ dò theo tên thư mục); cần xác nhận có spec hay không.
2. **Spec FR chi tiết** của Ghi tăng/Điều chỉnh/Ghi giảm CCDC, Phân bổ CCDC, Sổ CCDC, TSCĐ, Trả trước, Nghiệm thu, Kết chuyển, Phân bổ chung: chưa đọc (ngân sách); mức "hoàn chỉnh theo spec" chưa đối chiếu được.
3. **Bút toán của Ghi tăng/Điều chỉnh/Ghi giảm CCDC:** không thấy gọi `journalLineRepo` trong 3 service (hạch toán nằm ở Phân bổ CCDC) — suy ra từ code, chưa đối chiếu spec.
4. **tool-disposal 21 RPC** (brief nói 18) và **một số số RPC/route khác** lệch brief (tool-adjustment: 15 RPC/16 route; fixed-asset-depreciation 10 RPC/11 route): ánh xạ route->RPC mới suy luận từ số lượng, chưa mở từng handler BFF.
5. **Bảng DB của construction-common-cost-allocation** (không có repo trùng tên domain); **hàm `isUsedInCommonCostAllocation`** của standard-cost chưa xác nhận vị trí.
6. **Hàm `getNextDocuNo` của Ghi tăng** đã được sửa theo quyết định A (plan điều chuyển #10) hay chưa — chưa kiểm.
7. Chưa chạy test/ứng dụng; mọi số test là số `it(`/`test(` đếm từ mã nguồn (không tính `it.each` mở rộng).

---

## 9. Sổ sách, báo cáo tài chính, thuế, in ấn, dashboard

(Đường dẫn tương đối so với `d:/HoangHao/CLV/CLT_Office/clt-accounting/` trừ khi ghi khác. SVC = `acc-service/src`, BFF = `acc-bff/src`, FE = `acc-fe/src`.)

### Bảng tổng hợp nhóm
| ID | Tính năng | Trạng thái | Ghi chú |
|---|---|---|---|
| G7-7 | Khuôn màn báo cáo dùng chung (trial-balance) | Một phần | Khuôn nhất quán (applied-filter, queryKey, PDF server, Excel client); phân trang trong bộ nhớ ở trial-balance, Excel lặp N lần cả truy vấn; trigger EXCH_MNGSUM chỉ phục vụ báo cáo quỹ/ngân hàng |
| G7-1 | Nhật ký chung & sổ cái | Một phần | general-journal không có test nào; trial-balance thiếu spec 006 |
| G7-3 | Báo cáo tài chính (B01/B02/CF/Notes/Formula) | Một phần | Logic thật, nhiều test; SoFP golden `it.skip`, formula-setting không test |
| G7-2 | Sổ chi tiết | Một phần | account-ledger-kr & ledger-by-statistic-indicator không test service; lệch FR-008 queryDate |
| G7-4 | Thuế (VAT, kê khai, TNCN) | Một phần | Test dày (42-64/domain); thiếu spec ACTX10200000/TNCN-05; migration TaxPayrollTarget không rollback |
| G7-5 | In ấn & xuất Excel | Một phần | 1 RPC PrintReport, switch ~58 mã; 29 BFF controller có PDF; nhiều sổ chỉ có Excel |
| G7-6 | Dashboard kế toán | Một phần | Backend chỉ lưu pref; widget gọi API báo cáo (~20 call); không có spec.md |

---

### G7-7 Khuôn "màn báo cáo" dùng chung (mẫu: trial-balance, ACRP50100000) — Một phần
**Phạm vi code:** proto `acc-proto/src/app/acc/trial_balance` (RPC GetTrialBalance/GetMonthlyCash/GetFlowByDepartment); service `SVC/domains/trial-balance/`, repo `SVC/infrastructure/postgresql/repositories/trial-balance.repository.ts`; BFF `BFF/presentations/trial-balance/trial-balance.controller.ts`; FE `FE/features/accounting/trial-balance/index.tsx`, `FE/features/accounting/shared/{print,report-excel}`; PDF `SVC/domains/report-pdf/`.

**Luồng/Code chính (khuôn):**
- FE: form lọc giữ state "applied" tách khỏi giá trị đang nhập; bấm Tìm kiếm mới `setApplied` + `setRequestVersion(+1)` (`trial-balance/index.tsx:~150-160`). `params` suy từ `applied` (`:161-180`), `useTrialBalance` = `useQuery` với `queryKey ['trial-balance', corpCode, prdno, params, requestVersion]`, `enabled` khi có params, `keepPreviousData` (`FE/services/hooks/trialBalance.ts:5-15`). Chưa bấm tìm kiếm -> `ReportNotQueriedState`. Các hàm dùng chung `shared/reportSearchMessage|reportDateRange|fiscalDefaultPeriod|reportEmptyNotice|unpagedReport`; nút in/xuất chặn khi `hasUnappliedFilters()` hoặc đang fetch (`:393-405`, `:244-260`).
- BFF: `@Get('accounting/trial-balance')` -> `usecase.list` (gRPC `GetTrialBalance`) với `toPageRequest(query)`; `@Get('pdf')` -> `reportPdfUsecase.printReport({reportCode: TRIAL_BALANCE, payloadJson})` (controller:~25-95).
- Service: validate (RpcException cho ngày/`quickFiltersJson` tối đa 8 điều kiện: `trial-balance.service.ts:148-235`), gọi repo, lọc nhanh + **sắp xếp + cắt trang trong bộ nhớ** (`:238-300`, `resolvePaging` `SVC/utils/paging.ts`), tính `totals` chỉ trên dòng `acct_lv===1`.
- Repo (SQL thô chỉ-đọc qua `UserContextStorage.getManager()`, schema `acc_<coCd>`): một câu CTE (`WITH bizs AS … opening_rows … movement_rows … rolled_up`, `trial-balance.repository.ts:84-210`) đọc `AC_FINSTMT_ACC_AMT_T`/`AC_CUST_INIT_CROV_T` (số dư đầu kỳ theo kỳ `AC_PRDNO_T`) và **`AC_GNR_SLIP_T` thô** (DOCU_ST='1') cho phát sinh; roll-up cha-con bằng `LIKE code||'%'`.
- Run vs preview: "Run" = GET list (đọc trực tiếp). PDF "preview" = `usePrintPreview` (mở modal chọn mẫu `PrintTemplateSelectModal`, tải blob PDF từ `/pdf` rồi hiển thị; `fileName` đặt ở FE). Xuất Excel hoàn toàn client: `exportExcel` lặp `getTrialBalance({page:current,pageSize:100})` cho tới đủ `total` rồi `buildTrialBalanceWorkbook` (`trialBalanceExcel.ts`, xlsx-js-style) (`index.tsx:393-420`). Với báo cáo tài chính "run/lưu" (income-statement, cash-flow) có biến thể riêng, xem G7-3.

**Bảng DB:** `AC_FINSTMT_ACC_AMT_T`, `AC_CUST_INIT_CROV_T`, `AC_GNR_SLIP_T`, `AC_ACC_SBJ_T`, `AC_ORGZT_T`, `AC_PRDNO_T`.
**Test:** `trial-balance.service.spec.ts` (145 dòng), `trial-balance.repository.spec.ts` (mock `query`, không chạy SQL thật), `trial-balance-pdf.service.spec.ts`, `trialBalanceExcel.test.ts`. Không có test hiệu năng/explain.

**Điểm cần lưu ý (hiệu năng, có bằng chứng):**
1. Phân trang giả: mỗi lần đổi trang/sort/size đều chạy lại toàn bộ CTE rồi `slice` (`service:262-284`). Xuất Excel gọi N=ceil(total/100) lần -> N lần toàn bộ truy vấn trên `AC_GNR_SLIP_T`. Đề xuất: endpoint export một lần hoặc cache theo `requestVersion`.
2. **"Mỗi RPC một transaction"** (`SVC/infrastructure/interceptors/user-context.interceptor.ts:97-127`: `startTransaction` … `commitTransaction`, kể cả RPC chỉ đọc): báo cáo nặng giữ 1 kết nối + 1 transaction suốt thời gian chạy, không có `READ ONLY`/`statement_timeout` nào được thấy trong `infrastructure/postgresql` (grep không có `statement_timeout`) [Giả định: có thể cấu hình ở DataSource khác, chưa mở]. Nhiều báo cáo song song có thể cạn pool. PDF (`PrintReport`) cũng chạy lại truy vấn báo cáo trong transaction của nó.
3. Trigger `AC_EXCH_MNGSUM` (`SVC/infrastructure/postgresql/triggers/ac-exch-mngsum.trigger.ts`, migration `1791200000000-AcExchMngsumTrigger.ts`): trigger statement-level (transition table) trên `AC_GNR_SLIP_T` giữ bảng tổng hợp `AC_EXCH_MNGSUM_T` 1:1 với SP legacy. Nó **có phục vụ tốc độ đọc** nhưng chỉ cho báo cáo quỹ/ngân hàng ngoại tệ: `bank-balance-statement.repository.ts:196`, `bank-book.repository.ts:232`, `cash-balance.repository.ts:142`. Trial-balance, income-statement KHÔNG dùng nó (trial-balance đọc `AC_GNR_SLIP_T`; income-statement dùng `AC_DAYSUM_T` do `gnr-slip-summary.repository.ts:59-117` duy trì bằng code ứng dụng). Cái giá: mọi insert/update/delete slip kích hoạt thêm cập nhật bảng tổng; `bank-balance.repository.ts:17` còn ghi "nothing maintains that summary on Postgres" (quyết định D1) — comment đó **đã lỗi thời** sau khi trigger được thêm.
4. Migration index: `1791000000000-IncomeStatementIndexes.ts` tạo `IX_AC_DAYSUM_T_FINSTMT`, `IX_AC_GNR_SLIP_T_FINSTMT`, `IX_AC_FINSTMT_TIME_T_KEY` (không unique vì dữ liệu trùng — hoãn tới Phase 7b); `1790586800000-OtherSlipListIndexes.ts` (`IX_AC_SLIP_H_T_OTHER_SLIP_LIST`… cho danh sách phiếu khác). Cả hai lặp qua mọi schema `acc_%` + `saas_template_acc` (không có runner per-tenant -> tenant mới nhờ copy template). Chưa thấy index riêng cho trial-balance (truy vấn `AC_GNR_SLIP_T` dựa vào index FINSTMT trên cùng bảng — suy ra từ code, chưa chạy EXPLAIN).

---

### G7-1 Nhật ký chung & sổ cái (general-journal, general-journal-kr, ledger-general-journal-form, summary-of-accounts, trial-balance) — Một phần
**Phạm vi code:** proto `acc-proto/src/app/acc/{general_journal,general_journal_kr,ledger_general_journal_form,summary_of_accounts,trial_balance}`; service `SVC/domains/{general-journal,general-journal-kr,ledger-general-journal-form,summary-of-accounts,trial-balance}/` + repo `SVC/infrastructure/postgresql/repositories/{general-journal,general-journal-kr,ledger-general-journal-form,summary-of-accounts,trial-balance}.repository.ts`; BFF `BFF/presentations/<cùng tên>/`; FE `FE/features/accounting/<cùng tên>/`; spec `acc-spec-kit/specs/006-sprint6/bao-cao-quan-ly/{so-nhat-ky-chung,so-cai,bang-tong-hop-phat-sinh-tai-khoan}/spec.md` (+ `test-cases.md`, `legacy-analysis.md`); trial-balance không có spec 006 trong thư mục bao-cao-quan-ly (ACRP50100000, chỉ thấy tên trong code).

1. **Mục đích:** các báo cáo chỉ đọc từ bút toán `AC_GNR_SLIP_T`: sổ nhật ký chung (ACRP80100000), sổ cái hình thức nhật ký chung, bảng tổng hợp phát sinh tài khoản theo cặp TK/đối ứng, bảng cân đối tài khoản.
2. **Yêu cầu (spec 006):** Nhật ký FR-004..FR-021: không tự truy vấn khi mở; lọc theo ngày hạch toán; loại dòng 0 và `I30` có TK Nợ = TK Có (FR-011); gộp bút toán không làm mất/nhân đôi phát sinh (FR-012/013); sắp xếp mặc định `WRITE_DT, VOUCHERNO, SLIP_NO, DSPY_SEQ` (FR-014); double-click mở chứng từ gốc (FR-017); in mẫu `ACRP80100000_01.mrt` (FR-019). Sổ cái FR-009..FR-015 (khung trái TK theo bậc, số dư đầu kỳ = đầu niên độ + phát sinh trước kỳ, dòng cộng lũy kế quý). Tổng hợp phát sinh FR-009..FR-014 (nhóm theo cặp TK/đối ứng; chỉ TK lá FR-012).
3. **Luồng:** route phẳng `/accounting/<tên>`; chọn kỳ -> bấm Tìm -> lưới -> Excel/PDF -> double-click mở chứng từ (`general-journal/TableSection.tsx:119,360` `navigate(route)`/`onRowDoubleClick={openSlip}`).
4. **FE:** `general-journal`, `general-journal-kr`, `summary-of-accounts` dùng zustand `store.ts` (appliedQuery/draftQuery/requestId, `TableSection.tsx:62-85`) khác trial-balance (state cục bộ trong `index.tsx`) — hai kiểu khuôn song song; PDF qua `usePrintPreview` (`TableSection.tsx:287`), Excel client riêng mỗi màn (`generalJournalKrExcel.ts`, `summaryOfAccountsExcel.ts`, `ledgerGeneralJournalExcel.ts`). `general-journal` (VN) không có file Excel riêng trong thư mục: nút Excel tại `TableSection.tsx:326` [chưa mở handler, Chưa xác minh cách xuất].
5. **BE:** `general-journal.service.ts` validate tenant (`UNAUTHENTICATED/TENANT_REQUIRED`), `normalizeGeneralJournalQuery`, `resolvePaging`. Repo `general-journal.repository.ts:86-262` một câu `WITH base … journal(gộp) … filtered … page` với `COUNT/SUM` trên `filtered` và `jsonb_agg` cho trang -> **phân trang và tổng ở DB** (khác trial-balance phân trang trong bộ nhớ). Loại `I30` tại `:195-196`; LATERAL JOIN `SY_SYS_LANGUAGE_SY_CODE`, `SY_EXGR`, `AC_SALE_H_T`, `AC_TAX_H_T`, `SH_BANK_ACCT_T`. `summary-of-accounts.repository.ts` tương tự (`:110-169`, `GROUP BY ACC_SBJ_CD, OFFSET_ACC_SBJ_CD`, lọc `starts_with`). `ledger-general-journal-form` có 2 RPC `SearchAccounts` + `GetLines`; số dư đầu từ `AC_FINSTMT_ACC_AMT_T` + `AC_GNR_SLIP_T` (không dùng `AC_DAYSUM_T`, comment `:136`).
6. **API:** `GET accounting/general-journal` -> `GetGeneralJournal`; `/pdf` -> `ReportPdfService.PrintReport`(GENERAL_JOURNAL). `GET accounting/general-journal-kr` -> `GetGeneralJournalKr` (không có /pdf). `GET .../ledger-general-journal-form/{accounts,lines,pdf}` -> `SearchAccounts/GetLines`. `GET .../summary-of-accounts[/pdf]` -> `GetSummaryOfAccounts`. `GET .../trial-balance[/monthly-cash|/flow-by-department|/pdf]` -> `GetTrialBalance|GetMonthlyCash|GetFlowByDepartment`.
7. **Bảng:** `AC_GNR_SLIP_T`, `AC_ACC_SBJ_T`, `AC_ORGZT_T`, `AC_FINSTMT_ACC_AMT_T`, `AC_CUST_INIT_CROV_T`, `AC_SALE_H_T`, `AC_TAX_H_T`, `SH_BANK_ACCT_T`, `SY_EXGR`.
8. **Quyền:** tenant lấy từ `UserContextStorage` (không tin client — FR-003); quyền menu nằm ở FE/route [Chưa xác minh chi tiết].
9. **Quyết định:** loại `I30` và dòng không TK giữ theo legacy; tổng tính trên tập đã lọc nhanh; `AC_GNR_SLIP_T` thô thay vì `AC_DAYSUM_T`.
10. **Lỗi:** `RpcException` với `status.UNAUTHENTICATED/TENANT_REQUIRED`, `INVALID_ARGUMENT` cho ngày/`quickFiltersJson` (trial-balance:123-231); mã MSG_xxxx không thấy trong các service này (suy ra từ code).
11. **Test:** `general-journal`: **không có test nào** (service/repo/FE; không spec trong thư mục và grep chỉ thấy `reportLanguageKeys.test.ts` nhắc tên). `general-journal-kr`: `*.normalize.spec.ts`, `*.service.spec.ts`, `general-journal-kr.postgres.spec.ts` (190 dòng), FE `rows.test.ts`, `generalJournalKrExcel.test.ts`. `ledger-general-journal-form`: service spec 100 dòng, PDF label/renderer spec, FE excel test. `summary-of-accounts`: normalize 88 + service 83 dòng + FE `__tests__`. `trial-balance`: service 145, repo (mock) 43, PDF spec, FE excel test.
12. **Cải tiến:** (a) bổ sung test cho `general-journal` (gộp bút toán, `I30`, sort ổn định); (b) trial-balance đổi sang SQL paging/`LIMIT` hoặc cache; (c) thống nhất store (zustand vs state cục bộ); (d) trial-balance thiếu spec 006 trong thư mục -> khó đối chiếu FR.

---

### G7-3 Báo cáo tài chính (income-statement B02, statement-of-financial-position B01, cash-flow-statement, financial-statement-notes B09, formula-setting) — Một phần
**Phạm vi code:** proto `acc-proto/src/app/acc/{income_statement,statement_of_financial_position,cash_flow_statement,financial_statement_notes,formula_setting}`; service `SVC/domains/<5 domain>/` (repo `income-statement`, `statement-of-financial-position`, `cash-flow-statement[-run]`, `financial-statement-notes[-engine|-setup]`, `formula-setting`, `financial-statement-saved`, `financial-xml-export`); BFF `BFF/presentations/<cùng tên>/`; FE `FE/features/accounting/{income-statement,statement-of-financial-position,cash-flow-statement,financial-statement-notes,shared/formula-setting}`; spec `acc-spec-kit/specs/006-sprint6/bao-cao-tai-chinh/{bang-can-doi-tai-khoan,thuyet-minh-bao-cao-tai-chinh}`, `specs/007-sprint7/bao-cao-tai-chinh/{bao-cao-ket-qua-hoat-dong-kinh-doanh (chỉ Analysis_Migration_Plan + NghiepVu, không có spec.md), bao-cao-tinh-hinh-tai-chinh, luu-chuyen-tien-te-truc-tiep (có spec.md)}`; scripts `acc-service/scripts/{saas_template_acc_financial_xml_seed.sql,seed-notefs-column-catalog.sql}`.

1. **Mục đích:** lập, lưu, tính lại, in/xuất các báo cáo tài chính theo khung chỉ tiêu + công thức của từng công ty (TT200/TT133); thuyết minh B09; thiết lập công thức.
2. **Yêu cầu:** cash-flow spec FR-001..FR-010+ (tự tải khi mở, ghi nhớ chi nhánh, ý kiến kiểm toán bắt buộc khi tích "đã kiểm toán", kỳ trước, cộng chỉ tiêu theo dấu, kẹp không âm, làm tròn từng nhóm half-away-from-zero). Income-statement: quy tắc trong `ACRP50200000_B02DN_..._Analysis_Migration_Plan.md` (S6.3 hồ sơ ANNUAL/MONTHLY/RUN, S28/S29 trùng `AC_FINSTMT_TIME_T`). Mã reject trong service: `TENANT_REQUIRED, KEY_REQUIRED, DATE_RANGE_INVALID, TIME_TYPE_LOCKED_ANNUAL, COMPARE_SOURCES_REQUIRED, FISCAL_YEAR_NOT_FOUND, BOOKS_LOCKED, AUDIT_OPNN_REQUIRED, SAVE_NO_ROWS_WRITTEN, RUN_REQUIRES_TT133` (`income-statement.service.ts:106-897`).
3. **Luồng:** chọn chi nhánh/kỳ -> Xem dữ liệu (tính động từ sổ) -> chỉnh/nhập chỉ tiêu tay -> Lưu (upsert header+detail) / Tính lại bản đã lưu (`recalculate`) -> in PDF/Excel/XML thuế (B01 `export-xml`). Mỗi màn có modal chọn kỳ đã lưu và modal thiết lập công thức.
4. **FE:** income-statement (`index.tsx`, `PeriodSelectModal`, `BusinessModal`, `row-diff.ts`, `run-compare-dates.ts`, `exportExcel.ts`; 6 file test), SoFP (`StatementWorkspace`, `FormulaSetupModal`, `FormulaDuplicateCheckModal`, `SavedPeriodPickerModal`, `statementExcel.ts`; 1 test), cash-flow (`reportLifecycle.ts`, `useLeaveConfirm`, `ActivityModal`; 3 test), notes (`NotesWorkspace`, `NoteTree`, `setup/`; 3 test). Modal công thức dùng chung `shared/formula-setting/FormulaSettingModal.tsx`, dùng ở income-statement, SoFP, cash-flow và daily-fund-report-kr.
5. **BE:** công thức điều khiển báo cáo: chỉ tiêu ở `AC_ACC_SBJ_SYS_T` (khung theo `ACCT_TYPE_CD`+`FINSTMT_SEC`), dòng công thức ở `AC_ACC_SBJ_SYS_RELA_T` (`ACC_SBJ_SYS_CD, SEQ, IDC_SEC` dấu +/-, `CALC_TP`, `CALC_CD`, `DEF_YN`); reset = xóa và copy từ "default company" (`formula-setting.repository.ts:101-118,290-304`, `USP_ACCOMMON_SBJ_SYS_RESET`). Engine thuần không I/O `income-statement.engine.ts` (lá CALC_TP 2/3 = Σ ± số tiền theo `IDC_SEC`; clamp-to-zero khác nhau giữa profile ANNUAL/RUN và MONTHLY; chế độ `LEGACY_COMPAT|CORRECTED`). Số liệu lá lấy `AC_DAYSUM_T`, `AC_GNR_SLIP_T`, `AC_SALE_*`, `AC_ASMOVE_T`. SoFP roll-up CALC_TP=1 theo đồ thị (`statement-rollup.ts`) và drill-down (`statement-drill-down.ts`). Cash-flow `run` dùng `cash-flow-statement-run.repository.ts` (`AC_FINSTMT_ACC_AMT_T`, `AC_DAYSUM_T`, `AC_GNR_SLIP_T`). Báo cáo đã lưu: `AC_FINSTMT_SV_H_T`/`AC_FINSTMT_SV_D_T` (SoFP, cash-flow, notes, income-statement), thuyết minh còn `AC_NOTEFS_{INDT,COL,GRCOL,INDT_PER,CALC_D}_T`. XML thuế dựng bởi `financial-xml.builder.ts` với bảng `AC_XML_TAG_FINANCIAL_{MASTER,DETAIL,DEFAULT}` (seed 187 INSERT, `saas_template_acc_financial_xml_seed.sql`).
6. **API (RPC đếm theo controller):** income-statement 9 RPC (`GET /income-statement`, `saved`, `related-saved`, `business-slips` GET/POST, `drill-accounts`, `POST upsert|delete|recalculate|pdf`); SoFP ~10 RPC (`POST open`, `PUT`, `DELETE`, `recalculate-lines`, `GET saved-periods|formula-lines|formula-rela-duplicates|drill-down|export-xml|pdf`, `PUT formula-lines`) — brief ghi 10 RPC, controller có 11 `@GrpcMethod`; cash-flow 8 RPC (+`run`, `activity-slips`, `drill-targets`, `reports`); notes 20 RPC/21 route (`periods/{compute,rerun,latest,saved,next}`, `note`, `setup/*`, `reconciliation`, `export`, `pdf`); formula-setting 11 RPC (`indicators`, `lines`, `note-ref`, `rela-duplicates`, các `reset`).
7. **Bảng:** xem mục 5.
8. **Phân quyền:** tenant từ `UserContextStorage`; khóa sổ `BOOKS_LOCKED` chặn upsert/delete/recalculate (`cash-flow-statement.books-lock.spec.ts`).
9. **Quyết định:** engine thuần tách khỏi SQL; `AC_FINSTMT_TIME_T` index không unique vì dữ liệu trùng (migration `IncomeStatementIndexes`, hoãn Phase 7b); `formulaRelaDuplicateCheck` truyền qua metadata gRPC `x-formula-rela-duplicate-check` (`user-context.interceptor.ts:93`).
10. **Edge/lỗi:** xem mã ở mục 2; không thấy TODO/FIXME trong các domain này (grep).
11. **Test (đếm `it(`):** income-statement 52 (engine + service), cash-flow 13 (calculator + books-lock), notes 57 (rules, setup, export, print), SoFP chỉ 4 (`statement-rollup.spec`, `statement-drill-down.spec`) + 3 xml builder; **`statement-of-financial-position.golden.spec.ts` là `it.skip` (chạy tay, cần DB)** nên chưa có đối chiếu số liệu legacy tự động; **formula-setting không có spec** dù là nền tảng cho 4 báo cáo; SoFP service (open/save/recalculate) không có spec.
12. **Cải tiến:** (a) bật golden spec SoFP trên DB seed trong CI; (b) thêm test cho `formula-setting.service/repository` (reset, duplicate-check); (c) income-statement thiếu `spec.md` chuẩn (chỉ migration plan) -> khó truy FR; (d) chỉ mục trùng `AC_FINSTMT_TIME_T` chưa unique -> rủi ro dữ liệu.
Trạng thái "Một phần" vì: SoFP golden skip, formula-setting không test, SoFP/notes ít test so với mức rủi ro; code và RPC có logic thật, không stub.

---

### G7-2 Sổ chi tiết (subsidiary-ledger[-by-object|-by-partners], partner-account-ledger, account-ledger-kr, ledger-by-statistic-indicator, employee-balance-summary, daily-fund-report-kr) — Một phần
**Phạm vi code:** proto `acc-proto/src/app/acc/{subsidiary_ledger,subsidiary_ledger_by_object,subsidiary_ledger_by_partners,partner_account_ledger,account_partner_ledger,account_ledger_kr,ledger_by_statistic_indicator,employee_balance_summary,daily_fund_report_kr}`; service `SVC/domains/<cùng tên>/`, repo `SVC/infrastructure/postgresql/repositories/<cùng tên>.repository.ts`; BFF `BFF/presentations/<cùng tên>/`; FE `FE/features/accounting/<cùng tên>/`; spec `acc-spec-kit/specs/006-sprint6/bao-cao-quan-ly/so-chi-tiet-cac-tai-khoan`, `specs/007-sprint7/bao-cao-quan-ly/{chi-tiet-phat-sinh-tai-khoan-theo-chi-tieu-thong-ke (spec.md + note/), so-chi-tiet-tai-khoan-theo-doi-tuong-acrp80180000 (chỉ Migration Plan + test-cases), tong-hop-cong-no-nhan-vien}`, `specs/*/bao-cao-kr`; legacy `infoplus_accounting/my-documents/chi_tiet_phat_sinh_tai_khoan_theo_chi_tieu_thong_ke/` (8 file thấy: Analysis, Migration_Plan, bản "copy", và 5 note FanOut/KhoangNgay/2DongNoCo/CodeHelp).

1. **Mục đích:** các sổ chi tiết/tổng hợp theo tài khoản, đối tượng, đối tác, nhân viên, chỉ tiêu thống kê; báo cáo quỹ ngày (KR).
2. **Yêu cầu (ledger-by-statistic-indicator, ACRP80300000):** FR-004..FR-016: lưới phẳng, mỗi chứng từ đúng 2 dòng liền kề (Nợ/Có) mỗi dòng chỉ một vế (FR-012/013), tên KMCP ưu tiên giá trị lưu trên dòng bút toán (FR-015), loại dòng AMT=0 (FR-016), **luôn lọc theo ngày hạch toán, KHÔNG có lựa chọn đổi ngày trên UI (FR-008)**.
3. **Luồng:** chọn tài khoản/bộ phận/KMCP/ĐTTHCP/công trình qua picker (`AccountMultiPickerModal`, `DepartmentMultiPickerModal`, `ExpenseItemPickerModal`, `CostObjectPickerModal`) -> Xem dữ liệu -> lưới + Excel (`useTableExportExcel` từ `@clt-office/common-fe`, `TableSection.tsx:59,241`; không có nút in/PDF cho màn này). Sổ chi tiết kiểu master-detail: `subsidiary-ledger` (`accounts`->`lines`), `partner-account-ledger` (`customers`->`customer-accounts`->`lines`->`slip-lines`), `employee-balance-summary` (`balances`->`lines`, `department-totals`, `group-rows`).
4. **FE:** mỗi màn có `store.ts` zustand hoặc `query.ts` (khuôn ở G7-7); Excel client (`subsidiaryLedgerExcel.ts`, `exportExcel.ts`, `exportColumns.ts`); in PDF qua `report-pdf` cho subsidiary-ledger, -by-object, employee-balance-summary, daily-fund-report-kr (xem G7-5).
5. **BE:** `ledger-by-statistic-indicator.repository.ts:100-188` một CTE `filtered -> ranked` trên `AC_GNR_SLIP_T` + `LEFT JOIN SY_EXGR` chỉ theo `EXGR_CD` (cố ý giữ legacy, comment ghi rủi ro nhân đôi dòng nếu cùng `EXGR_CD` ở nhiều `ACCT_TYPE_CD` — khớp note `ACRP80300000_SY_EXGR_ACCT_TYPE_CD_FanOut_Note.md`); Nợ=`DEB_CRD='3'`, Có=`'4'`; tổng và phân trang bằng window `count(*) OVER()`/`SUM() OVER()` + `pagingTail` (phân trang ở DB). Loại `I30` cùng TK hai vế. Service chỉ validate `DATE_RANGE_REQUIRED/INVALID`. `daily-fund-report-kr` có builder (`daily-fund-report-kr.builder.ts`) + CRUD danh mục khoản mục quỹ (`ListFundItems/CreateFundItem/UpdateFundItem/DeleteFundItem/*FundItemAccount`, bảng khoản mục + `AC_*` quỹ) — chức năng cấu hình lẫn trong báo cáo.
6. **API:** subsidiary-ledger `GET accounts|lines|pdf` -> `SearchSubsidiaryLedgerAccounts|GetSubsidiaryLedgerLines`; by-object `GET /` -> `FindLedger`; by-partners `GET balance-accounts|partners|ledger-accounts|lines` -> `SearchBalanceAccounts|GetPartners|SearchLedgerAccounts|GetLines`; partner-account-ledger `GET customers|customer-accounts|accounts|lines|slip-lines` (5 RPC); account-ledger-kr `GET accounts|lines|voucher-lines` (3 RPC); ledger-by-statistic `GET /` -> `GetLedgerByStatisticIndicatorLines`; employee-balance `GET balances|lines|department-totals`, `POST group-rows`, `GET pdf`; daily-fund-kr `GET summary|details|pdf|fund-items…` (9 RPC).
7. **Bảng:** `AC_GNR_SLIP_T`, `SY_EXGR`, `AC_ACC_SBJ_T`, `AC_FINSTMT_ACC_AMT_T` (số dư đầu), `SH_CUST_T`, `AC_ORGZT_T` và các bảng khoản mục quỹ của KR (chưa mở).
8. **Phân quyền:** tenant từ session (`TENANT_REQUIRED`); quyền menu FR-003 [Chưa xác minh phía FE route].
9. **Quyết định:** dùng `AC_GNR_SLIP_T` thô thay `AC_DAYSUM_T` cho số dư; giữ hành vi legacy kể cả rủi ro fan-out.
10. **Lỗi/edge:** `DATE_RANGE_REQUIRED`, `DATE_RANGE_INVALID`, `TENANT_REQUIRED`.
11. **Test (đếm `it(` trong service/repo spec):** subsidiary-ledger 15 (+`subsidiary-ledger.postgres.spec.ts`), by-object 28, by-partners 13, partner-account-ledger 27, employee-balance-summary 14, daily-fund-report-kr 49. **Không có test service:** `account-ledger-kr` (0; chỉ 1 FE test `exportColumns.test.ts`), `ledger-by-statistic-indicator` (0 service/repo; chỉ FE `query.test.ts`).
12. **Cải tiến / lệch spec:** (a) `ledger-by-statistic-indicator` thiếu test dù có nhiều nhánh (I30, fan-out, 2 chế độ ngày); (b) **lệch FR-008:** repo vẫn hỗ trợ `queryDate` ('1'=`WRITE_DT`, '2'=`SLIP_DT`, `repository:~118-121`, `normalize.ts:50` mặc định '1') và FE có form item `name='queryDate'` (`SearchSection.tsx:232`) — spec nói không có lựa chọn ngày trên UI; chưa rõ control có bị ẩn không [Giả định: mặc định '1' là "ngày hạch toán" theo ánh xạ legacy, chưa đối chiếu]; (c) account-ledger-kr không test; (d) by-object chỉ có Migration Plan, không `spec.md`.
Trạng thái "Một phần": logic thật ở mọi tầng, nhưng 2 màn không test service, lệch FR-008 chưa giải quyết.

---

### G7-4 Thuế (sales-vat-statement, purchase-vat-statement, tax-declaration-info, tax-declaration-list + TNCN 05/KK) — Một phần
**Phạm vi code:** proto `acc-proto/src/app/acc/{sales_vat_statement,purchase_vat_statement,tax_declaration_info,tax_rate}` (+ proto của `tax_declaration_list` [Chưa xác minh đường dẫn]); service `SVC/domains/{sales-vat-statement,purchase-vat-statement,tax-declaration-info,tax-declaration-list}/`; repo `SVC/infrastructure/postgresql/repositories/{sales-vat-statement,purchase-vat-statement,tax-declaration-info,tax-declaration-list,tax-return-tncn}.repository.ts`; BFF `BFF/presentations/{sales-vat-statement,purchase-vat-statement,tax-declaration-info,tax-declaration-list}/` (không có presentation `tax-return-tncn` riêng); FE `FE/features/accounting/{sales-vat-statement,purchase-vat-statement,tax-declaration-info,tax-declaration-list,tax-return-tncn}`; migration `1791900000000-TaxDeclarationDeleteLog.ts`, `1792000000000-TaxPayrollImport.ts`, `1792100000000-TaxPayrollTarget.ts`; spec `acc-spec-kit/specs/007-sprint7/bao-cao-thue/{bang-ke-hoa-don-ban-ra-mau-quan-tri,bang-ke-hoa-don-mua-vao-mau-quan-tri}` (legacy-analysis, spec-draft, spec.md, user-flow, mockup), `specs/007-sprint7/thue/thong-tin-ke-khai-thue/spec.md` (96 lần "FR-"), `thue/bang-ke-thu-mua-khong-hoa-don-02-tndn`.

1. **Mục đích:** bảng kê hóa đơn bán ra/mua vào (mẫu quản trị), thông tin kê khai thuế của công ty, danh sách tờ khai thuế (xem/xóa/phụ lục) và lập tờ khai 05/KK-TNCN từ bảng lương nhập Excel.
2. **Yêu cầu:** `thong-tin-ke-khai-thue/spec.md` (FR đánh số, tới ≥FR-060). Migration `TaxDeclarationDeleteLog` trích **ACTX10200000 FR-060/061** (nhật ký xóa tờ khai, Batch ID khi xóa ≥2 tờ khai) nhưng **không có thư mục spec riêng cho "Danh sách tờ khai thuế" (ACTX10200000) và TNCN 05** — chỉ thấy tham chiếu từ spec thong-tin-ke-khai-thue (grep). Spec bảng kê bán ra không dùng định dạng "FR-" nên không đếm được yêu cầu.
3. **Luồng:** Danh sách tờ khai -> lọc kỳ (`INVALID_PERIOD|PERIOD_RANGE|QUICK_FILTER_*`) -> Mở (`open`, `MISSING_DETAIL`), phụ lục, Xóa (`check-delete` rồi `delete`, ghi log) -> Thêm mới (`AddPeriodDrawer`) -> Thuế TNCN: chọn tháng lương, nhập Excel (validate rồi save), `tncn05/prepare` -> `tncn05/save`.
4. **FE:** `tax-declaration-list/{AddPeriodDrawer,AppendixSection,import/}`, `tax-return-tncn/` (components, helpers), mỗi màn có `__tests__`. Bảng kê VAT có `components/hooks/helpers/store.ts`.
5. **BE:** `tax-declaration-list.service.ts` (`createReject('TAX_DECLARATION_LIST')`; mã `INVALID_SALARY_MONTH`, `PAYROLL_TOO_MANY_ROWS`, `PAYROLL_HAS_ERRORS`, `NOT_FOUND`, `NOTHING…`); logic thuần tách `*.rules.ts`, `payroll-import.rules.ts`, `tncn05.rules.ts`, `tncn05.khbs.ts` (kê khai bổ sung). `tax-return-tncn.controller.ts` nằm cùng gRPC service `TaxDeclarationListService` (`GetTncn05/PrepareTncn05/SaveTncn05`). VAT statements: builder + merge (`purchase-vat-statement.merge.ts`) trên nhiều nguồn mua/bán.
6. **API:** `GET accounting/sales-vat-statement` -> `GetSalesVatStatement`; `GET accounting/purchase-vat-statement` -> `GetPurchaseVatStatement`; `accounting/tax-declaration-info` `GET/PUT/tax-offices/locations` -> `GetTaxDeclarationInfo|SaveTaxDeclarationInfo|SearchTaxOffice|SearchLocation`; `accounting/tax-declarations` 12 route -> 12 RPC (`SearchTaxDeclarations, ListTaxDeclarationAppendices, OpenTaxDeclaration, CheckDeleteTaxDeclarations, DeleteTaxDeclarations, ListPayrollMonths, ValidatePayrollImport, ImportPayroll, GetPayrollSummary, GetTncn05, PrepareTncn05, SaveTncn05`). Cả hai bảng kê VAT chỉ có `GET /` (không có `/pdf`; kiểm Excel FE chưa mở).
7. **Bảng:** sales-vat: `AC_TAX_H_T, AC_TAX_PURCSALE_T, AC_TAX_PURCSALE_GROUP_VOUCHER_T, AC_PURCSALE_H_T, AC_SALE_H_T, AC_SALE_D_T, AC_SVC_PURCSALE_T, AC_GNR_SLIP_T, AC_SLIP_H_T, SH_CUST_T, SY_TAX_RATE_H_T, SY_ENV_BILL_T, PM_ITEM_UNIT`; purchase-vat: `AC_ITM_PURCSALE_T, AC_CSBK_H_T`, … tương tự; info: `AC_DECLARE_TAX, AC_BRC_TAXOFC_T, AC_H_TAXOFC_T, AC_LOCATION`; list/TNCN: `AC_ACV_RPT_T, AC_REDCLR_T, AC_REDCLRD_T, AC_PRV_ALCTN_TAX_T, AC_EINV_H_T, AC_TAX_H_T` và bảng mới `AC_TAX_PAYROLL_MONTH_T` (một file/tháng, nhập lại thì thay toàn bộ dòng) + `AC_TAX_PAYROLL_LINE_T` (+ cột `TARGET_TP`: 1 cư trú HĐLĐ>=3 tháng, 2 không cư trú, 3 cư trú không ký HĐLĐ).
8. **Quyền:** tenant từ session; chưa mở kiểm quyền menu.
9. **Quyết định:** bảng lương lưu theo công ty+tháng, dùng chung mọi tờ khai trùng tháng; migration idempotent per-tenant bằng `forEachSchemaWithTable`; `TaxPayrollTarget.down()` **từ chối rollback** ("Restore the pre-migration database backup") — không đảo ngược được.
10. **Lỗi:** mã ở mục 5.
11. **Test (`it(`):** sales-vat 45 (`__tests__`), purchase-vat 47, tax-declaration-info 42, tax-declaration-list 64 (rules, payroll-import, tncn05, khbs, `tax-return-tncn.service.spec`); FE có `__tests__` ở cả 5 thư mục. Không có test hạ tầng cho 3 migration.
12. **Cải tiến:** (a) bổ sung spec riêng cho ACTX10200000 và TNCN-05 (hiện chỉ code + comment tham chiếu); (b) migration TaxPayrollTarget không rollback được; (c) VAT statements không có PDF server [Giả định: chỉ xuất Excel client, chưa xác minh]. Trạng thái "Một phần": logic và test dày nhưng thiếu spec cho 2 khối lớn, một số phần chưa mở (FE Excel/quyền).

---

### G7-5 In ấn & xuất Excel (report-pdf, FE shared/print, shared/report-excel) — Một phần
**Phạm vi code:** service `SVC/domains/report-pdf/` (`report-pdf.service.ts`, `layouts/*-pdf.service.ts`, `renderers/*-report-pdf.renderer.ts`, `common/report-pdf.util.ts`); BFF `BFF/domains/report-pdf/report-pdf.usecase.ts` + các controller báo cáo; FE `FE/features/accounting/shared/{print,report-excel}`, `FE/components/pdf/PdfViewerModal.tsx`, `FE/hooks/useFetchPdf`; thư viện `pdfkit ^0.20.2` (acc-service), `xlsx-js-style ^1.2.0` (acc-fe).

1. **Mục đích:** in PDF phía server cho báo cáo/chứng từ, xuất Excel phía client.
2. **Yêu cầu:** từng spec ghi mẫu in legacy (ví dụ so-nhat-ky-chung FR-019: `ACRP80100000_01.mrt`, A4 ngang, lề 10 mm; FR-020/021: Excel dữ liệu đã tra cứu, chặn khi lưới trống). Không có spec chung cho in ấn.
3. **Luồng:** FE `usePrintPreview` (28 màn dùng): `canOpen()` chặn khi lọc chưa áp dụng/đang tải -> `PrintTemplateSelectModal` chọn mẫu -> `useFetchPdf` gọi `GET|POST .../pdf` bằng `http` với `responseType:'blob'`, `URL.createObjectURL` -> `PdfViewerModal`. Excel: `useTableExportExcel` (`@clt-office/common-fe`, 54 file dùng) hoặc workbook riêng bằng xlsx-js-style (37 file), hoặc `groupedReportExcel.ts` + `useCheckedExport.ts` cho lưới master có ô tick; dữ liệu Excel lấy bằng cách tải lại toàn bộ trang (trial-balance: vòng lặp `pageSize:100`, xem G7-7).
4. **FE:** `shared/print/{PrintTemplateSelectModal,usePrintPreview}`; `shared/report-excel/{groupedReportExcel,useCheckedExport}` (test `groupedReportExcel.test.ts`).
5. **BE:** một RPC duy nhất `ReportPdfService.PrintReport(reportCode, fromDt, toDt, compName, compAddress, acctTypeCd, payloadJson,…)` (`report-pdf.controller.ts`) -> `ReportPdfService.render` là `switch(reportCode)` ~58 hằng trong `REPORT_PDF_CODES` (`report-pdf.service.ts:45-112, 182-290`) chuyển tới renderer/layout; mỗi layout tự gọi service dữ liệu rồi vẽ bằng `PDFDocument` (`report-pdf.util.ts`). Trả `{content bytes, filename, contentType}`; BFF `res.send(Buffer.from(content))` (`trial-balance.controller.ts:~70-95`). Số tiền đọc thành chữ: `read-amount-in-words.ts`, `read-vnd-in-words.ts`.
6. **API:** BFF controller có gọi `printReport(`: bank-balance-statement, bank-book, cash-book, cash-flow-statement, cash-receipt, daily-fund-report-kr, employee-balance-summary, financial-statement-notes, fixed-asset-disposal, general-journal, income-statement, ledger-general-journal-form, other-slips, payable-detail, payable-summary, purchase-slip, purchase-without-invoice, receivable-detail, receivable-summary, sales-customer-receipt, sales-invoice, sales-slip, sales-summary, service-purchase, statement-of-financial-position, subsidiary-ledger, subsidiary-ledger-by-object, summary-of-accounts, trial-balance (29 controller, grep). Chỉ Excel phía server: RPC `ExportExcel` của financial-statement-notes (grep 1 controller).
7. **Bảng:** không riêng; dữ liệu lấy qua service/repo của từng báo cáo (mọi lần in chạy lại truy vấn trong transaction của RPC).
8. **Phân quyền:** như API báo cáo (tenant từ session).
9. **Quyết định:** PDF server (đồng nhất mẫu, font, khổ giấy, đọc số thành chữ) vs Excel client (không tải server, nhưng phải kéo hết dữ liệu qua REST phân trang).
10. **Lỗi:** FE `errorMessage` + `onError` của `usePrintPreview`; `daily-fund-report-kr/printError.ts` xử lý riêng.
11. **Test:** `report-pdf.service.spec.ts` chỉ 4 `it`; spec theo layout: trial-balance, cash-flow, income-statement, subsidiary-ledger(+by-object), summary-of-accounts, employee-balance-summary, receivable-detail/summary, goods-receipt, purchase-without-invoice, fixed-asset-disposal, daily-fund-report-kr-print.service.spec, `read-amount-in-words.spec.ts`; SoFP/notes/payable/sales-summary layout không thấy spec riêng [Chưa xác minh từng file].
12. **Cải tiến:** (a) **không có PDF**: general-journal-kr, account-ledger-kr, ledger-by-statistic-indicator, partner-account-ledger, subsidiary-ledger-by-partners, sales/purchase-vat-statement, tax-declaration-list (grep `usePrintPreview` = 0 trong các thư mục FE đó; chúng chỉ có Excel) — chưa rõ có yêu cầu in hay không; (b) `switch` 58 nhánh -> registry; (c) xuất Excel nên có endpoint một lần (đã nêu G7-7).

---

### G7-6 Dashboard kế toán (dashboard pref, FE dashboard + accountant-dashboard) — Một phần
**Phạm vi code:** service `SVC/domains/dashboard/` (controller, service 107 dòng, `dashboard.service.spec.ts` 7 `it`), repo `SVC/infrastructure/postgresql/repositories/dashboard-pref.repository.ts` (76 dòng); migration `1791300000000-DashboardPref.ts`, `1791900000000-DashboardPrefType.ts`; BFF `BFF/presentations/dashboard/` (`GET`,`PUT`); FE `FE/features/accounting/{dashboard,accountant-dashboard}` + `FE/services/api/dashboard.ts`; spec `acc-spec-kit/specs/008-sprint8/dashboard-ke-toan/` chỉ gồm mockup HTML (`tong-quan.html`, `nguon-du-lieu.html`, `dc-lite.js`) — **không có spec.md/plan.md**.

1. **Mục đích:** dashboard cho kế toán trưởng (CHIEF) và kế toán viên; thẻ KPI, doanh thu-chi phí-lợi nhuận, dòng tiền, tuổi nợ, thuế GTGT, TSCĐ, v.v.
2. **Yêu cầu:** `nguon-du-lieu.html` có ma trận widget ↔ công thức/tài khoản ↔ API và đề xuất API gộp (`dashboard/summary|monthly|aging|widget/{code}|layout`, vì hiện cần ~20 lần gọi); ghi nhận sai lệch số liệu UAT (B02 giá vốn dấu âm, TK 112 âm, TK 335 dư Nợ…).
3. **Luồng:** mở dashboard -> mỗi widget tự gọi API báo cáo hiện có (react-query, `query.ts`) -> người dùng chỉnh bố cục/ẩn hiện/độ rộng/màu (`ColorSettings.tsx`, `store.ts`) -> lưu `PUT dashboard`.
4. **FE:** `dashboard/constants.ts` định nghĩa 12 widget mặc định `kpi, plc, snap, fa, cash, bank, art, apt, grp, top, wip, quick` (rộng 12-cột); `accountant-dashboard` có `DebtWidget, DueWidget, OtherWidgets, calc.ts, query.ts (3 `placeholderData`)`; recharts ^3.10.1.
5. **BE:** domain `dashboard` **chỉ lưu preference**: RPC `GetMyDashboardPref`, `SaveMyDashboardPref` (validate `INVALID_ARGUMENT`, `UNAUTHENTICATED`; `dashboard.service.ts:28-92`), bảng `AC_DASHBOARD_PREF_T`, khóa (tenant, công ty, user, loại dashboard) — migration `DashboardPrefType` bỏ PK cũ (tên PK khác nhau giữa tenant) để mỗi loại (CHIEF/…) có layout riêng, dòng cũ thành CHIEF; `down()` chỉ dev (xóa dữ liệu).
6. **API:** `GET/PUT accounting/dashboard` -> `GetMyDashboardPref/SaveMyDashboardPref`. Dữ liệu widget **không qua domain dashboard**: FE gọi trực tiếp API báo cáo có sẵn (import trong 2 thư mục FE): `trialBalance` (kể cả `monthly-cash`, `flow-by-department` — endpoint viết riêng "for the accounting dashboard" ở `trial-balance.controller.ts`), `receivableSummary`, `payableSummary`, `receivableDetailByInvoice`, `payableDetailByInvoice`, `salesSummary`, `bankBalanceStatement`, `fixedAssetDepreciation`, `employeeBalanceSummary`, `dueInvoices`, `partners`, `chartOfAccounts`, `dashboard`.
7. **Bảng:** `AC_DASHBOARD_PREF_T` (pref) + toàn bộ bảng của các báo cáo nguồn (G7-1/2/3).
8. **Phân quyền:** pref theo user phiên (`UNAUTHENTICATED`).
9. **Quyết định:** không có endpoint tổng hợp, widget "Điểm cần chú ý" mô tả sinh phía BFF nhưng thực tế BFF dashboard chỉ có GET/PUT pref [Giả định: tính ở FE `calc.ts`, chưa mở]; B02 không thấy trong import FE (api `incomeStatement` không được import) -> widget lợi nhuận có vẻ dựng từ trial-balance/monthly thay vì B02 như mockup [Giả định].
10. **Lỗi:** per-widget loading/error trong `WidgetParts.tsx`.
11. **Test:** service 7 `it`; FE `__tests__` ở cả 2 thư mục. Widget/query/calc không rõ độ phủ.
12. **Widget nguồn thật vs tĩnh:** tất cả widget số liệu đọc từ API thật; tĩnh/cấu hình: thanh `quick` (ô lối tắt có icon từ mockup, `OtherWidgets.tsx:257-282`) và bố cục mặc định. ~20 lần gọi khi tải trang (theo mockup) -> mỗi lần là 1 RPC = 1 transaction (G7-7) và trial-balance không cache. Số liệu đúng-sai phụ thuộc dữ liệu UAT bất thường nêu ở mục 2. Trạng thái "Một phần": thiếu spec, không có endpoint gộp, chưa xác minh từng widget.

---

### Chưa rõ / không xác minh được trong nhóm này
1. Proto: đường dẫn proto của `tax_declaration_list`, và số RPC chính xác SoFP (controller có 11 `@GrpcMethod`, brief nói 10) / notes (liệt kê được 20 tên RPC, brief nói 21) — chưa đối chiếu .proto.
2. Phía FE chưa mở: handler Excel của `general-journal` (`TableSection.tsx:326`), phân quyền menu/route cho mọi báo cáo, Excel của VAT statements, widget-level logic của dashboard (`calc.ts`) và có/không widget lợi nhuận dùng B02.
3. Lệch spec: `queryDate` của ledger-by-statistic-indicator (FR-008) và control FE `SearchSection.tsx:232` — chưa biết có ẩn không; chưa đối chiếu "ngày hạch toán" = `SLIP_DT` hay `WRITE_DT`.
4. Hiệu năng chưa đo: chưa chạy EXPLAIN; chưa tìm `statement_timeout`/cấu hình pool ở DataSource (G7-7 mục 2) — [Giả định] chưa mở `tenant-data-source` manager.
5. Chưa đọc: `financial-statement-notes-engine.repository.ts` logic (21 RPC), `cash-flow-statement-run.repository.ts` chi tiết, `account-ledger-kr` logic, `daily-fund-report-kr.builder.ts`, các layout PDF cụ thể, `tax-declaration-info` rule chi tiết, `scripts/seed-notefs-column-catalog.sql` (chỉ biết có 2 INSERT) và file FE `shared/formula-setting/*` ngoài tên.
6. Spec thiếu/không chuẩn: B02 (income-statement), ACRP80180000 (by-object), ACTX10200000 + TNCN-05, dashboard-ke-toan (chỉ mockup), trial-balance (ACRP50100000) — "không có spec.md" trong thư mục tương ứng.

---
