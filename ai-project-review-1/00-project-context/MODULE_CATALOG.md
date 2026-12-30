# MODULE_CATALOG — Danh mục module nghiệp vụ và tính năng

> Nhãn: **[Đã xác minh]** · **[Giả định]** · **[Chưa rõ]**.
> Đường dẫn tính từ `d:\HoangHao\CLV\CLT_Office`.

## 0. Cách đọc tài liệu này

**Mức xác minh (cột "XM")** cho từng module:
- **A** — đã mở code ở cả 4 tầng (proto, service, BFF, FE) và đối chiếu. Hiện chỉ có `tool-transfer` (xem §13) và `sales-slip` (xem `ARCHITECTURE_ANALYSIS.md` §8.3, chủ yếu tầng service).
- **B** — đã đọc danh sách RPC/`@GrpcMethod` của module (tên RPC phản ánh tính năng, chưa đọc thân hàm).
- **C** — chỉ thấy tên thư mục / tên module; **mô tả chức năng là suy luận từ tên**, cần kiểm chứng trước khi dùng ở giai đoạn sau.

**Số liệu toàn hệ thống** (đếm trực tiếp):

| Hạng mục | Số lượng | Nguồn |
|---|---|---|
| Domain trong `acc-proto/src/app/acc/` | 126 thư mục (125 service + `common`) | `ls`, `grep '^service '` |
| `.proto` / `service` / `rpc` | 241 / 125 / **689** | `grep` trên `acc-proto/src/app` |
| `@GrpcMethod` trong acc-service | 691 lần xuất hiện (gồm cả file test, nên ≈ 689 RPC) | `grep -r` |
| Thư mục domain acc-service | 125 (trong đó `slip-common` là thư viện, `circular-80` chỉ có module) | `ls src/domains` |
| Controller acc-bff | 122 | `find *.controller.ts` |
| Feature acc-fe (`features/accounting`) | 123 thư mục; `pages/accounting`: 118 | `ls` |
| Spec trong `acc-spec-kit` | 159 `spec.md`, 8 sprint | `find` |
| Màn hình legacy (WinForms) | 420 `.csproj`, 393 thư mục màn dưới `AccountingManagement` | `find` |

**Giới hạn đối chiếu**: tên thư mục giữa các tầng **không luôn trùng** (FE dùng `partners`, `fixed-asset-categories`, `fixed-asset-disposal-list`, `tool-categories`…; BFF dùng `other-slips`; service dùng `other-slip`). Vì vậy so khớp theo tên cho ra nhiều "thiếu F" (vd `partner`, `fixed_asset_disposal`, `invoice_template`…) nhưng phần lớn chỉ là **khác tên**, không phải thiếu. Không kết luận thiếu tầng nào khi chưa mở thư mục.

**Mã màn legacy** có dạng 4 chữ + 8 số (ví dụ `ACTO10200000`). Ý nghĩa tiền tố (ACTO, ACTA, ACPS, ACBK, ACRP, ACMA, ACSA…) được **suy ra** từ tên khu vực/màn, chưa có bảng chú giải chính thức [Giả định].

---

## 1. Danh mục dùng chung (Master data)

| Module (service domain) | Tính năng nhìn thấy từ RPC | XM | Ghi chú / liên kết |
|---|---|---|---|
| `company` (14 RPC) | chọn công ty (`GetSelectableCompanies`), xác thực quyền (`VerifyCompanyAccess`), `CreateCompany`, cấu hình kế toán ban đầu (`company-defaults.util.ts`) | B | Spec sprint 2 `company-management`, `tao-du-lieu-ke-toan-cong-ty` |
| `chart-of-accounts` | CRUD tài khoản, `ValidateChartOfAccountsImport` | B | Spec S1 `chart-of-accounts`; legacy bảng `AC_ACC_SBJ_T` |
| `default-account` | `InitDefaultAccounts`, tài khoản ngầm định | B | Mã nghiệp vụ gửi/thu hồi tiền gửi kỳ hạn thực tế là **80410/80420** (không phải 80370/80380 như spec) — xem §6 |
| `transfer-account` | tài khoản kết chuyển | C | Legacy `ACMA20200000`; tài liệu `docs/Transfer Account/` |
| `partner` (13), `partner-class` | đối tác, nhóm đối tác | B | Spec S1 `business-partners` |
| `item` (24 RPC, nhiều nhất), `item-group`, `item-unit` | vật tư/hàng hóa, nhóm, đơn vị tính | B | Legacy `ACMA10350000` (Item), `ACMA10360000` (ItemGroup) |
| `warehouse` | kho | C | Spec S1 |
| `tax-rate`, `payment-term`, `currency`, `invoice-template` | thuế suất, điều khoản thanh toán, tiền tệ, mẫu hóa đơn | C | Spec S1, S5 |
| `employee`, `organization`, `bank`, `bank-account` (10) | nhân viên, tổ chức, ngân hàng, tài khoản NH | B/C | `employee-objects` ở FE gắn theo dõi đối tượng nhân viên (migration `EmployeeObjectTracking`) |
| `cost-object`, `expense-item`, `expense-group`, `investment-project`, `construction` | đối tượng chi phí, khoản mục, nhóm chi phí, dự án đầu tư, công trình | C | Legacy `ACMA10370000` (Expense Code); spec cost-object import Excel |
| `common-code`, `system-code`, `acc-common`, `env-setting` | mã chung, mã hệ thống, thiết lập môi trường | C | |
| `voucher-number-rule`, `voucher-renumber` | quy tắc đánh số chứng từ; đánh lại số (`CheckRenumberConflicts`, `ApplyRenumber`) | B | Spec S3 `thong-tin-he-thong` |
| `formula-setting` (11) | công thức báo cáo | C | Dùng cho báo cáo tài chính |
| Import Excel danh mục | `ValidateChartOfAccountsImport`, import đối tượng chi phí, import chứng từ khác | B | Spec S2 `nhap-excel` (5), S3 (4), S4 (2), S6 (1), S7 (1); `@clt-office/common-fe` có component `import-excel` |

## 2. Số dư đầu kỳ

| Module | Tính năng | XM |
|---|---|---|
| `opening-balance` (19 RPC) | nhập số dư đầu kỳ tài khoản/đối tượng; có phần tiền gửi có kỳ hạn (migration `OpeningTermDepositDetail`) | B |
| `opening-inventory` | tồn kho đầu kỳ | C |
| `opening-construction`, `opening-wip` | dở dang công trình / chi phí dở dang theo đối tượng | C |

Spec: S3 `nhap-so-du-ban-dau` (inventory, WIP dự án, WIP theo đối tượng chi phí); S8 `so-du-dau-ky` (TK 1281/1288).

## 3. Tiền mặt (Cash)

| Module | Tính năng | XM | Màn FE / ghi chú |
|---|---|---|---|
| `cash-receipt` | phiếu thu tiền mặt; có hạng mục **import Excel** (`cash-receipt-import.*`, còn `TODO(import)` chờ PO duyệt) | B | `features/accounting/cash-receipt` |
| `cash-payment` (9) | phiếu chi tiền mặt | B | `cash-payment` |
| `cash-ledger`, `cash-book` | danh sách thu/chi tiền mặt, sổ quỹ | B | `cash-ledger`, `cash-book`; ghi chú luồng xóa ở `notes/cash-ledger-delete-flow.md`, `cash-ledger-user-flow.md` |
| `cash-out-exchange-rate` | tính tỷ giá xuất quỹ | B | `cash-out-exchange-rate` |
| `daily-fund-report-kr` | báo cáo quỹ ngày (Hàn Quốc) | C | |

Spec S3 `tien-mat` (thu/chi), S4 `danh-sach-thu-chi-tien-mat` + 2 import Excel, S5 báo cáo sổ chi tiết quỹ tiền mặt.

## 4. Tiền gửi ngân hàng và tiền gửi có kỳ hạn

| Module | Tính năng | XM | Ghi chú |
|---|---|---|---|
| `bank-receipt` | phiếu thu tiền gửi (`Thu tiền gửi`) | B | |
| `bank-payment` | phiếu chi tiền gửi (`Chi tiền gửi`); `docs/Chi tien gui/` có implementation-plan + `Task02…Task18_*_Summary.md` | B | Legacy `ACBK10250000`; tài liệu phân tích 12 file |
| `bank-customer-receipt` (10), `bank-vendor-payment` (9), `sales-customer-receipt` (10) | thu tiền khách hàng qua NH, trả tiền NCC qua NH, thu tiền bán hàng | B | Legacy `ACBK10300000` (trả tiền hàng tiền gửi) |
| `bank-cash-ledger` | danh sách thu/chi tiền gửi | B | FE `bank-deposit-ledger-list` |
| `bank-book`, `bank-balance-statement` | sổ tiền gửi NH, bảng kê số dư NH | B | Spec S4 `bao-cao-tien-gui` |
| `term-deposit-settlement` | **Thu tiền gửi lãi suất** (tất toán sổ tiền gửi có kỳ hạn) | B | Phiếu lưu như B10 với `IN_OUT_CD='17'`, mã màn ảo `B10T`; điểm vào là dropdown "Thu tiền gửi" trên danh sách thu–chi tiền gửi; nhánh `feat/term-deposit-settlement` [theo ghi chú dự án 2026-11-10/11] |
| `term-deposit-ledger` | sổ/bảng kê tiền gửi có kỳ hạn | C | chỉ có module + service, không có controller riêng [Giả định: gọi nội bộ] |
| Chi tiền gửi kỳ hạn (qua `bank-payment`, lý do 17) | tạo sổ gửi khi chi tiền gửi với "Theo dõi sổ tiền gửi" bật | B | Spec S8 `deposit-module` (5 spec) |

Điểm cần nhớ [theo ghi chú dự án, chưa đối chiếu lại bằng code ở đợt này]:
- Tài khoản ngầm định: gửi = **80410** (Nợ 1281 dải 128 / Có 1121 dải 112), thu hồi gốc = **80420**; hai mã này có trên DB `acc_sambu` nhưng **chưa có** trong seed/migration của repo.
- Bảng `AC_TERM_DEPOSIT_T` có 2 dạng trên dev (chỉ `acc_sambu` có dạng cột mà code dùng) — cần giải quyết trước release.
- Cột `settlement_slip_no` mới chỉ được đọc, chưa có code ghi.

Spec: S3 `tien-gui` (chi/thu/trả tiền hàng), S4 `danh-sach-thu-chi-tien-gui`, S8 `deposit-module`.

## 5. Mua hàng và hóa đơn đầu vào

| Module | Tính năng | XM |
|---|---|---|
| `purchase-slip` (11 RPC) | chứng từ mua hàng; còn `TODO` MSG_6886 (TGXK đích danh) ở `purchase-slip.service.ts:1921` | B |
| `service-purchase` (11) | chứng từ mua dịch vụ | B |
| `purchase-without-invoice` | mua hàng không hóa đơn | C |
| `purchase-invoice`, `purchasing-invoice` | hóa đơn đầu vào (nhập hóa đơn) | B | Legacy `ACPS10250000` (27 tài liệu phân tích, nhiều nhất), `ACPS10200000` |
| `purchase-list`, `purchasing-invoice-list` | danh sách chứng từ/hóa đơn mua | B | Legacy `ACPS20150000`; `notes/purchasing-invoice-list-delete-check-split-note.md` |
| `payables`, `payable-*` | công nợ phải trả: tổng hợp, chi tiết, theo hóa đơn, bản admin | B/C |
| Phân bổ giảm giá / phí | `slip-discount-allocation.ts`, `slip-fee-allocation.ts` trong `slip-common` | B |

Spec: S3 `mua-hang` (3), S4 `ds-mua-hang`, S5–S6 `hoa-don-dau-vao`, S7 `chung-tu-mua-hang` import Excel/in; S6 `bao-cao-mua-hang` (6).

## 6. Bán hàng và hóa đơn đầu ra

| Module | Tính năng | XM |
|---|---|---|
| `sales-slip` (10 RPC) | chứng từ bán hàng: list, `NextVoucherNo`, save, delete (preview/force), in giấy đề nghị thanh toán (PDF) | **A (service) / B** |
| `sales-invoice`, `sales-invoice-list` | hóa đơn đầu ra và danh sách | B/C |
| `sale-order`, `sales-list` | đơn bán hàng và danh sách | C | Legacy `ACSA10110000` (đơn bán) |
| `sales-customer-receipt` | thu tiền hàng | B |
| `receivable-*`, `sales-summary` | công nợ phải thu: tổng hợp, chi tiết, theo hóa đơn, bản admin; tổng hợp bán hàng | B/C |
| `ar-allocation/*` (trong `slip-common`) | phân bổ FIFO công nợ phải thu | B |

Spec: S5 `ban-hang` (5), `hoa-don-dau-ra` (2); S6 `bao-cao-ban-hang` (6).
**Hóa đơn điện tử**: không thấy tích hợp ở hệ mới; legacy có (BKAV, Viettel…) — xem `TECH_STACK.md` §7 [Chưa rõ].

## 7. Tài sản cố định (TSCĐ)

| Module | Tính năng | XM |
|---|---|---|
| `fixed-asset-acquisition` (11) | ghi tăng TSCĐ | B |
| `fixed-asset-depreciation` (10) | khấu hao + danh sách | B |
| `fixed-asset-disposal` (12) | ghi giảm TSCĐ + danh sách | B |
| `fixed-asset-revaluation` (10) | đánh giá lại TSCĐ | B |
| `fixed-asset-category` | nhóm TSCĐ | B |
| `fixed-asset-statement` | báo cáo/sổ TSCĐ | C |

Spec: S2 categories, S4 `danh-sach-tscd`/`ghi-tang-tscd`, S5 `khau-hao-tscd`, S7 `danh-gia-lai-tscd`/`ds-ghi-giam-tscd`.

## 8. Công cụ dụng cụ (CCDC)

7 domain service (`tool-*`) và ~12 thư mục FE.

| Module | RPC | Tính năng | XM |
|---|---|---|---|
| `tool-acquisition` | 12 | ghi tăng CCDC | B |
| `tool-adjustment` | 15 | điều chỉnh CCDC (`tool-adjustment-list` ở FE) | B |
| `tool-transfer` | 13 | **điều chuyển CCDC** — chi tiết §13 | **A** |
| `tool-disposal` | 18 | ghi giảm CCDC (`tool-disposal-list`) | B |
| `tool-cost-allocation` | 12 | phân bổ chi phí CCDC (`tool-cost-allocation-list`) | B |
| `tool-category` | 3 | nhóm CCDC (`tool-categories` ở FE) | B |
| `tool-statement` | — | sổ/báo cáo theo dõi CCDC (`tool-book`, `tool-statement` ở FE) | C |

Legacy: `ACTO10200000` (điều chuyển; 16 tài liệu phân tích), `ACTO10100000`, `ACTO20250000`, `ACTO20300000`, `ACTO20350000`. Spec: S5 (4) + S8 (5: điều chỉnh, điều chuyển, ghi giảm và 3 danh sách) + báo cáo `so-theo-doi-ccdc`.
Quyết định nghiệp vụ đã chốt cho điều chuyển [theo ghi chú dự án]: khi Sửa, loại chính chứng từ đang sửa khỏi tồn kho (hằng `EXCLUDE_EDITED_SLIP_FROM_STOCK`, lệch có chủ đích so với legacy mục S16); tên bộ phận tra `AC_ORGZT_T` trước, nếu thiếu dùng tên do picker gửi (phương án C, 2026-10-28).

## 9. Chi phí trả trước, xây dựng và giá thành

| Module | Tính năng | XM |
|---|---|---|
| `prepaid-expense`, `prepaid-expense-allocation`, `prepaid-expense-allocation-sheet` | khai báo chi phí trả trước, phân bổ, bảng phân bổ (FE còn có `prepaid-expense-allocation-execute`) | C |
| `construction`, `construction-inspection`, `construction-cost-transfer`, `construction-common-cost-allocation` (10) | công trình, nghiệm thu, kết chuyển chi phí, phân bổ chi phí chung | B/C |
| `cost-period`, `standard-cost-construction` | kỳ giá thành, giá thành tiêu chuẩn công trình | C |

Spec: S5 `tong-hop` (chi phí trả trước), `gia-thanh-tieu-chuan-cong-trinh` (bộ Spec Kit đầy đủ duy nhất: spec, plan, tasks, research, data-model, quickstart, contracts); S6 `gia-thanh` (4).

## 10. Nghiệp vụ tổng hợp / cuối kỳ

| Module | Tính năng | XM |
|---|---|---|
| `other-slip`, `other-slip-import` | chứng từ khác, import Excel | B | Legacy `ACTA10100000` |
| `general-journal`, `general-journal-kr` | nhật ký chung | B |
| `profit-loss-carryover` (8) | kết chuyển lãi lỗ (Preview/Save) | B | Legacy `ACTA10150000` (engine kết chuyển có tài liệu riêng) |
| `fx-revaluation` | đánh giá lại ngoại tệ: `LoadContext`, `Revaluate`, `BuildVoucher`, `SaveVoucher`; còn `TODO(NC-2)` ở `fx-revaluation.service.ts:1181` chờ BA | B |
| `book-lock` | khóa sổ kỳ kế toán: `GetBookLock`/`SaveBookLock` | B |
| `closing-balance-carryforward` (FE) | kết chuyển số dư cuối năm | C |
| `dashboard`, `accountant-dashboard` (FE) | bảng điều khiển kế toán, lưu preference người dùng | B | Spec S8 `dashboard-ke-toan` |

Spec: S5 `tong-hop`, S6 `tong-hop` (6: đánh giá lại ngoại tệ, kết chuyển lãi lỗ, kết chuyển số dư cuối năm, khóa sổ, tính tỷ giá xuất quỹ), S7 `tong-hop` (kiểm soát chứng từ ngoại tệ sau khóa kỳ).

## 11. Sổ sách và báo cáo

| Nhóm | Module service | XM |
|---|---|---|
| Sổ cái, nhật ký, tổng hợp | `summary-of-accounts`, `trial-balance`, `general-journal`, `ledger-general-journal-form`, `ledger-by-statistic-indicator` | B/C |
| Sổ chi tiết | `subsidiary-ledger`, `subsidiary-ledger-by-object`, `subsidiary-ledger-by-partners`, `partner-account-ledger`, `account-ledger-kr` | B/C |
| Báo cáo tài chính | `income-statement`, `statement-of-financial-position` (10), `cash-flow-statement`, `financial-statement-notes` (21, nhiều thứ hai) | B |
| Báo cáo khác | `employee-balance-summary`, `daily-fund-report-kr`, `fixed-asset-statement`, `tool-statement`, `bank-balance-statement`, `term-deposit-ledger` | C |
| Thuế | `purchase-vat-statement`, `sales-vat-statement`, `tax-declaration-info`, `tax-declaration-list` (+ `tax-return-tncn`), migrations `TaxDeclarationDeleteLog`, `TaxPayrollImport`, `TaxPayrollTarget` | B/C |
| In ấn | `report-pdf` (`PrintReport`, `pdfkit`) | B |

Legacy tương ứng: `ACRP53100000` (sổ quỹ/tiền gửi, 11 tài liệu), `ACRP80300000` (sổ chi tiết theo chỉ tiêu thống kê, 12 tài liệu); nhóm `90_Report_Collection` ở legacy có 114 mục — phần lớn báo cáo là tiền tố ACRP (110 project).
Spec: S6 `bao-cao-quan-ly` (4), `bao-cao-tai-chinh` (2), `bao-cao-kr`; S7 `bao-cao-quan-ly` (3), `bao-cao-tai-chinh` (3), `bao-cao-kr` (5), `bao-cao-thue` (2), `thue`.

## 12. Thư viện nghiệp vụ dùng chung: `slip-common` (80 file)

| Chức năng | File | XM |
|---|---|---|
| Đánh số chứng từ (preview/resolve, khóa `FOR UPDATE`) | `voucher-number.ts` | A |
| Khóa sổ / kỳ mở | `book-lock.ts`, `book-lock-rule.ts` | A |
| Dựng dòng bút toán Nợ/Có | `journal-lines.ts` (335 dòng), `sales-journal.ts`, `purchase-journal.ts`, `purchasing-invoice-journal.ts`, `fx-journal.ts` | A (`journal-lines`) / B |
| Ngoại tệ: chặn sửa phiếu sau đánh giá lại | `fx-period-guard.ts`, `foreign-exchange-revaluation.ts` | B |
| Công nợ | `ar-allocation/*`, `debt-offset.ts` | B |
| Tính tiền, thuế, chiết khấu, phí | `slip-calc.ts`, `slip-tax.ts`, `slip-discount-allocation.ts`, `slip-fee-allocation.ts` | B |
| Kiểm tra / xóa / liệt kê | `slip-validation(-runner).ts`, `slip-delete-preview.ts`, `slip-list.ts`, `related-slips.ts`, `purcsale-delete-guard.service.ts` | B |
| Chế độ loại chứng từ | `voucher-category-regime.ts` | C |

Bên proto: `slip_common` cung cấp `SlipTaxHeader`, `JournalLine`, `SaveSlipResponse`, `DeleteSlipsRequest/Response`, `SlipWarning`, `SlipDeleteNote`. Bên FE: `features/accounting/slip-common/` (`PaymentPanel`, `TaxPanel`, `SlipListView`, `useSlipListDelete*`, `useDeleteCheckFlow`…).

## 13. Trace chi tiết một module: Điều chuyển CCDC (`tool-transfer`)

Đã đối chiếu 4 repo (kết quả bảng đầy đủ ở `ARCHITECTURE_ANALYSIS.md` §8.4):

- **Proto** `tool_transfer.proto`: 13 RPC — Search, Get, GetToolStock, GetToolAllocationDefault, Save, Delete, CheckHasDataAfter, PreviewNextVoucher, SearchTools, ListHolderDepts, GetAdjacent, ListSlips, DeleteToolTransfers (dùng `slip_common.DeleteSlipsRequest` để hỗ trợ xóa nhiều + preview).
- **Service**: 13 `@GrpcMethod` khớp 1-1; logic ở `tool-transfer.service.ts`, kiểm tra ở `tool-transfer-validator.ts`, tính toán ở `tool-transfer-calc.ts`; hơn 10 file spec theo từng luồng.
- **BFF**: `@Controller('accounting/tool-transfer')`, 15 route REST (list, slips, delete nhiều, stock, distribution-default, preview-voucher, tools, holder-depts, has-data-after, tạo, lấy theo `:membSlipNo`, adjacent, xóa, sửa).
- **FE**: route `/accounting/tool-transfer` và `tool-transfer-list`; màn gồm header form, tab dòng điều chuyển, tab phân bổ (`DistributionTab`), picker CCDC và bộ phận giữ, danh sách + tìm kiếm.
- **DB**: `AC_TOOL_SLIP_H_T`, `AC_TOOL_DEP_USE_T`, `AC_ORGZT_T` (xuất hiện trong service; chưa quét hết).
- **Pattern danh sách**: theo `tool-cost-allocation-list` — thêm 2 RPC (list + delete-many có `preview`) [theo ghi chú dự án `reference_screen_analyzer_output_and_existing_code`].

## 14. Module ngoài ACC (nền tảng dùng chung)

| Repo | Module | Tính năng | XM |
|---|---|---|---|
| com-service | `auths` | đăng nhập, refresh, blacklist token, device trust (OTP, mail bảo mật), link đặt lại mật khẩu | B |
| | `admin-users`, `roles`, `access-roles`, `access-role-buttons`, `menus`, `buttons`, `menu-buttons`, `access-menu` | người dùng, vai trò, menu, nút, phân quyền (`PermissionService.checkUserPermission`) | B |
| | `companies`, `company-codes` (+ `tenant-limit`, `accounting-init`) | đăng ký tenant, hồ sơ công ty, giới hạn tenant, khởi tạo kế toán | B |
| | `master-codes`, `countries`, `currencies`, `holidays`, `working-calendars`, `language`, `language-management`, `system-config`, `administrative`, `organizations`, `employees` | danh mục dùng chung, i18n, lịch làm việc, tổ chức | B |
| | `currencies` (nhà cung cấp tỷ giá Vietcombank + job đồng bộ) | tỷ giá | B |
| | `audit-log`, `batch-jobs`, `common-outbox`, `common-saga`, `com-cache`, `files`, `upload-file`, `hrm-employee-sync`, `hrm-batch-sync`, `kafka` | nhật ký, batch, outbox, saga, cache Redis tùy chọn, file, đồng bộ nhân sự từ HRM qua Kafka | B |
| com-bff | 38 thư mục controller (admin + 13 thư mục `notification-*`) | REST cho admin và proxy thông báo | B |
| com-fe | users, roles, menus, company profile, audit log, tenants; notification types/templates/channels/delivery monitor/SMTP; message management, currencies | giao diện quản trị | B |
| ntfc-service | `delivery`, `inbox`, `template`, `type`, `channel-*`, `smtp-config`, `browser-push`, `profile`, `user-profile`, `notification` | kênh EMAIL/SMTP, BROWSER/WEB_PUSH, IN_APP; Kafka consumer, pg-boss (5 queue); FCM, Messenger, quiet hours, digest **chưa làm** (deferred) | B |
| clt-common-fe | buttons, custom-table, form, input, modals, drawer, import-excel, module-switcher, side-nav, shell, user-menu, user-settings, device-verify, theme | thư viện UI dùng chung | B |
| host-fe | shell, đăng nhập/quên/đặt lại mật khẩu, Google OAuth, RequireAuth, SideNav/AppHeader, inbox, user guide | micro-frontend host | B |

## 15. Ánh xạ module → sprint đặc tả (`acc-spec-kit/specs/`)

| Sprint | Số `spec.md` | Trọng tâm |
|---|---|---|
| 001 foundation | 23 | khung hệ thống (đăng nhập, email, file, thông báo), danh mục dùng chung |
| 002 tenant-admin | 32 | quản lý tenant/user/role/menu, nhân viên, audit log, Excel import, số dư tài khoản, tạo dữ liệu kế toán công ty |
| 003 | 19 | mua hàng, tiền mặt, tiền gửi, số dư đầu kỳ, nhập Excel, thông tin hệ thống |
| 004 | 11 | báo cáo tiền gửi, danh sách mua hàng/thu chi, TSCĐ ghi tăng, import Excel thu chi |
| 005 | 22 | bán hàng, hóa đơn đầu ra/đầu vào, CCDC, khấu hao TSCĐ, tổng hợp, giá thành tiêu chuẩn công trình |
| 006 | 27 | báo cáo bán/mua/quản lý/tài chính/KR, giá thành, tổng hợp cuối kỳ |
| 007 | 19 | báo cáo KR/quản lý/tài chính/thuế, đánh giá lại TSCĐ, import/in chứng từ mua hàng |
| 008 | 6 + 5 (deposit) | CCDC (điều chỉnh/điều chuyển/ghi giảm), tiền gửi có kỳ hạn, dashboard kế toán |

Lưu ý: số `spec.md` là số file, **không** phải số màn đã hoàn thành. Trạng thái (`Status`) từng spec chưa được đọc [Chưa rõ]. Thư mục `specs-sprint8-deposit/specs/008-sprint8-deposit-module/deposit-module/` không theo quy tắc 4 cấp của `SPEC-GUIDELINES.md`.

## 16. Việc còn dang dở / TODO đã thấy trong code

| Vị trí | Nội dung |
|---|---|
| `acc-service/src/domains/fx-revaluation/fx-revaluation.service.ts:1181` | `TODO(NC-2)`: guard "đã kê khai thuế" chờ BA xác nhận |
| `acc-service/src/domains/purchase-slip/purchase-slip.service.ts:1921`, `purchase-slip.repository.ts:670` | MSG_6886 (TGXK đích danh) chưa xử lý |
| `acc-service/src/domains/cash-receipt/cash-receipt-import.*` | `TODO(import)` chờ PO duyệt |
| `acc-service/src/domains/partner/partner.service.ts:127` | Phase 2 |
| `acc-service/src/infrastructure/postgresql/repositories/circular-80.repository.ts:25` | "pending" |
| `acc-fe/src` | 21 TODO/FIXME (chưa liệt kê) |
| Tiền gửi có kỳ hạn | seed 80410/80420 + DDL `AC_TERM_DEPOSIT_T` chưa vào migration; sổ khai báo đầu kỳ có tất toán được không (spec mâu thuẫn, chờ PO) [theo ghi chú dự án] |

## 17. Việc nên làm tiếp để nâng mức xác minh (giai đoạn 01)

1. Chọn các module bạn trực tiếp làm và nâng lên mức **A** (đọc đủ 4 tầng): CCDC (`tool-acquisition/adjustment/disposal/cost-allocation`), tiền gửi có kỳ hạn, tài khoản ngầm định, import Excel đối tượng chi phí.
2. Với mỗi module: đọc `Status` trong `spec.md`, đối chiếu với code và test, ghi rõ phần nào đã hoàn thành.
3. Lập bảng ánh xạ chính xác tên thư mục giữa proto ↔ service ↔ BFF ↔ FE (hiện chỉ so khớp theo tên).
