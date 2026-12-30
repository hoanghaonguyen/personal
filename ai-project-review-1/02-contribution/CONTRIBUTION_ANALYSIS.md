# CONTRIBUTION_ANALYSIS — Đóng góp cá nhân vào dự án CLT Office (phân hệ Kế toán)

> Giai đoạn 02 (Individual contribution). Dựa trên `../00-project-context/` và `../01-feature-analysis/FEATURE_ANALYSIS.md`.
> Ngày khảo sát: 2026-11-29. Nguồn: lịch sử git cục bộ của 14 repo trong workspace. **Chưa có nội dung CV** (thuộc giai đoạn 03).
> Tài liệu này mô tả **bằng chứng có thể kiểm chứng**, không phải đánh giá hiệu suất. Mục §8 nói rõ những gì git **không** cho phép kết luận.

---

## 0. Phạm vi, dữ liệu và cách đọc

**Danh tính tác giả.** Toàn bộ số liệu lấy theo `Hao Nguyen <hao.nh@cyberlogitec.com>`. Các tác giả khác có tên gần giống (Nam Nguyen, Hieu Nguyen, Nguyen Hung) là **người khác**, đã loại ra. Có 1 commit mang danh tính `Hao NH <hao.nh@clv.local>` ở `clt-common-fe` (2026-11-04, `fix(InputNumberCell): preserve string type for amount fields via stringMode`); **bạn đã xác nhận là của bạn** nên được tính vào số liệu (đã merge vào `develop`, có kèm test).

**Cách đếm.**
- Chỉ đếm commit **không phải merge**, trên **mọi nhánh** (kể cả nhánh chưa merge), **loại `refs/stash`** (các commit `index on develop: …` là stash, không phải commit thật — đã phát hiện và loại).
- Khử trùng lặp commit bị rebase/cherry-pick (cùng email + thời điểm tác giả + thông điệp).
- **Loại nhánh `feature/purchase-invoice-p60`** (37 commit, 28–29/09) theo quyết định của bạn (nhánh bỏ). **Mọi con số trong tài liệu này không gồm nhánh đó.** Nhánh vẫn còn trong repo; mình không xóa nó.
- "Đã merge" = commit nằm trong `origin/develop` (hoặc `origin/main` với `acc-spec-kit`) **tính đến lần fetch cuối (2026-11-27)**; chưa fetch lại nên có thể đã lệch.
- Số dòng chia theo loại file: `source`, `test`, `i18n`, `docs`, `config`, `sql`, `generated` (lockfile, `*.generated.*`). Khi nói "dòng code" chỉ tính `source` và `test`; `generated` luôn loại.
- Tỷ lệ sở hữu module = số commit của bạn chạm vào module ÷ số commit của mọi tác giả chạm vào module đó (trong cùng repo). Đây là chỉ số thô: một commit có thể chạm nhiều module, và module "dùng chung" bị chia nhỏ.

**Khác biệt so với con số ở giai đoạn 00.** Giai đoạn 00 trích số commit trên *nhánh đang checkout* và có tính merge commit (ví dụ acc-fe 230). Số liệu ở đây là **commit không merge trên mọi nhánh, khử trùng lặp** (acc-fe 230, sau khi loại nhánh P60 bị bỏ), nên **hai bộ số khác nhau về cách đếm**, không mâu thuẫn.

---

## 1. Tóm tắt

| Chỉ số | Giá trị |
|---|---|
| Commit trong 4 repo ACC (proto + service + BFF + FE) | **424** (33 + 113 + 48 + 230) |
| Trong đó thực chất (loại bump version/changeset proto) | 385 |
| Đã vào `origin/develop` | 412 / 424 (97%); khoảng 12 commit còn trên nhánh khác (§7) |
| Commit ở `acc-spec-kit` (tài liệu/spec) | 14 (+27.548 dòng tài liệu) |
| Ngoài ACC | `com-service`: 1 commit (xóa cấu hình kế toán, 2026-08-13); `clt-common-fe`: 1 commit (fix `InputNumberCell`, 2026-11-04, có kèm test, đã merge) |
| Khoảng thời gian | 2026-07-14 → 2026-11-27 (137 ngày lịch, **74 ngày có commit**, 54%) |
| Dòng code thêm (source) | proto 2.375 · service 19.397 · BFF 4.878 · FE 40.145 (tổng ≈ 66.800) |
| Dòng test thêm | service 17.977 · BFF 1.680 · FE 8.080 (tổng ≈ 27.700) |
| Thứ hạng theo số commit trong nhóm tác giả | service **1/16** · BFF 2/16 · FE 2/18 · proto 3 trong số người thật (sau tài khoản CI và 2 người khác; 4/16 nếu tính cả bot) |
| Tỷ lệ commit trên tổng commit repo | service 14,7% · FE 11,7% · BFF 11,3% · proto 6,1% |

**Năm thông điệp chính (mỗi thông điệp có bằng chứng ở các mục sau):**

1. **Giao hàng xuyên suốt 4 tầng + tài liệu.** Cùng một tính năng thường có commit ở proto → service → BFF → FE, kèm spec/kế hoạch ở `acc-spec-kit`. Đây không phải đóng góp chuyên một tầng.
2. **Chủ đạo (≥ 80% commit của module, ở 3 tầng trở lên) cho 4 mảng**: Điều chuyển CCDC (nhập liệu + danh sách), Tiền gửi có kỳ hạn (tất toán/thu lãi), Ghi giảm CCDC, và Chi tiết phát sinh TK theo chỉ tiêu thống kê. Đồng sở hữu (40–70%) ở Chi tiền gửi, Danh sách thu/chi tiền gửi và Hóa đơn đầu vào.
3. **Test đi cùng code ở backend.** Service: số dòng test thêm ≈ 93% số dòng source thêm; 48/51 commit `feat` của bạn có kèm file test (94%). FE thấp hơn: 45/67 (67%), tỷ lệ dòng test/source 0,20.
4. **Tăng tốc rõ rệt theo thời gian**: 28 → 50 → 60 → 159 → 127 (đến 27/11) commit mỗi tháng, đi cùng việc chuyển từ màn đơn lẻ sang các mảng lớn nhiều tầng.
5. **Quy trình AI-assisted là một phần cách làm việc** (spec-kit, SDD ledger, `screen-analyzer`) và bạn muốn nêu rõ nó như một điểm mạnh trong CV (giai đoạn 03). Nhánh `feature/purchase-invoice-p60` (37 commit) đã **được loại khỏi đóng góp** theo quyết định của bạn; giai đoạn 01 đọc đúng `develop` nên không bị ảnh hưởng.

---

## 2. Số liệu theo repo

| Repo | Commit (bạn / tổng) | Tỷ lệ | Hạng | Đã merge | Ngày hoạt động | Khoảng thời gian |
|---|---|---|---|---|---|---|
| acc-proto | 33 / 544 | 6,1% | 3 người thật (sau bot CI 220 commit và 2 người 40/35 commit) | 32 | 23 | 07-14 → 11-23 |
| acc-service | 113 / 771 | 14,7% | **1** | 111 | 44 | 07-14 → 11-25 |
| acc-bff | 48 / 425 | 11,3% | 2 | 46 | 29 | 07-14 → 11-25 |
| acc-fe | 230 / 1.973 | 11,7% | 2 | 223 | 67 | 07-15 → 11-27 |
| acc-spec-kit | 14 / 462 | 3,0% | — | 11 | 11 | 08-06 → 11-05 |

Số tác giả khác nhau mỗi repo: 16 (proto/service/bff), 18 (fe), 22 (spec-kit), đã tính cả tài khoản CI. Dự án là nỗ lực đội nhóm lớn; đóng góp của bạn là một phần đáng kể chứ không phải toàn bộ.

**Khối lượng thay đổi (thêm/xóa):**

| Repo | source | test | i18n | docs | ghi chú |
|---|---|---|---|---|---|
| acc-proto | +2.375 / −73 | — | — | +264 | + 1.460 dòng sinh tự động (loại) |
| acc-service | +19.397 / −1.143 | **+17.977** / −351 | +290 | +114 | + 5.669 dòng sinh tự động (loại) |
| acc-bff | +4.878 / −232 | +1.680 | — | +225 | + 6.143 dòng sinh tự động (loại) |
| acc-fe | +40.145 / **−11.439** | +8.080 / −472 | +3.618 | +126 | 11.439 dòng xóa phản ánh nhiều lần viết lại |
| acc-spec-kit | — | — | — | **+27.548** | spec, kế hoạch, Q&A với BA |

**Loại commit** (phân loại theo tiền tố thông điệp; **nhiều commit không theo quy ước** nên số này chỉ là gần đúng): service ≈ 61 feat / 22 fix; FE ≈ 78 feat / 82 fix / 16 refactor; BFF ≈ 29 feat / 2 fix. Ở FE, số `fix` gần bằng `feat`, phản ánh nhiều vòng chỉnh sửa UX/validation sau khi ra màn.

---

## 3. Dòng thời gian

| Tháng | Commit (4 repo ACC) | Nội dung chính (từ thông điệp commit) |
|---|---|---|
| 07/2026 (từ 14/07) | 28 | Khởi tạo màn Cấu hình kế toán (DEV-010), Tài khoản kết chuyển (DEV-019), swagger BFF (DEV-027), chỉnh UI/popup |
| 08/2026 | 50 | Import Excel đối tượng chi phí (DEV-055), sửa nhóm bug 070–079, áp dụng design system (DEV-093: tax rate, bank account), bộ chọn nhiều giá trị cho nhóm vật tư, **Chi tiền gửi** (service/BFF/proto/FE, 21–27/08), gỡ cấu hình kế toán (13/08) |
| 09/2026 | 60 | Viết lại FE Chi tiền gửi thành màn full-page (05/09), **nối Danh sách thu/chi tiền gửi vào API thật** (14/09), DEV-133, danh sách hóa đơn mua vào (DEV-186), spec Hóa đơn đầu vào (nhánh P60 đã loại khỏi số liệu) |
| 10/2026 | **159** | **Hóa đơn đầu vào (DEV-185)** và danh sách có xóa nhiều loại phiếu (01–02/10), **DEV-226** chi tiết phát sinh TK theo chỉ tiêu (08/10), chuẩn hóa popup lỗi lưu, **Điều chuyển CCDC** toàn bộ vòng đời (22–23/10, 26 commit trong một ngày), fix tên bộ phận (29/10) |
| 11/2026 (đến 27/11) | 127 | **Tiền gửi có kỳ hạn** (10–16/11), danh sách điều chuyển (17/11), **danh sách điều chỉnh** (20/11), **danh sách ghi giảm CCDC** (23–25/11), sửa số dư đầu kỳ ngoại tệ (27/11) |

Ngày nhiều commit nhất: 23/10 (26), 22/10 (20), 11/11 (20), 20/11 (20), 01/10 (18).

---

## 4. Bản đồ đóng góp theo tính năng

Quy ước cột: `bạn/tổng` = số commit của bạn / số commit của mọi tác giả chạm vào module đó trong repo tương ứng. Phân loại vai trò theo tỷ lệ: **Chủ đạo** ≥ 70%, **Đồng sở hữu** 35–70%, **Hỗ trợ** < 35%.

| Mảng tính năng (ID giai đoạn 01) | proto | service | BFF | FE | Vai trò | Trạng thái giai đoạn 01 |
|---|---|---|---|---|---|---|
| Điều chuyển CCDC — nhập liệu (G6-1) | 3/3 | 30/31 | 10/12 | 31/37 | **Chủ đạo** | Hoàn chỉnh (đã xác minh) |
| Điều chuyển CCDC — danh sách (G6-1) | — | — | — | 9/9 | **Chủ đạo** (FE) | Hoàn chỉnh |
| Tiền gửi có kỳ hạn: tất toán/thu lãi (G4-8) | 2/2 | 13/17 | 1/1 | 15/17 | **Chủ đạo** | Một phần |
| Ghi giảm CCDC + danh sách (G6-2) | 1/2 | 4/5 | 2/4 | 12/16 | **Chủ đạo** (service, FE) | Một phần |
| Điều chỉnh CCDC + danh sách (G6-2) | 1/2 | 6/9 | 1/2 | 7/17 | Đồng sở hữu | Một phần |
| Chi tiết phát sinh TK theo chỉ tiêu thống kê (G7-2) | 2/2 | 2/2 | 1/1 | 6/14 | **Chủ đạo** (proto, service, BFF) | Một phần |
| Chi tiền gửi B40/B50 (G4-4) | 3/4 | 10/20 | 1/2 | 43/85 | Đồng sở hữu (≈ 50%) | Một phần |
| Danh sách thu/chi tiền gửi (G4-6) | 4/8 | 10/31 | 2/4 | 31/57 | Đồng sở hữu (≈ 50%) | Một phần |
| Hóa đơn đầu vào `purchasing-invoice` + danh sách (G5-3, G5-4) | 3/3 | 10/18 | 3/5 | 36/73 | Đồng sở hữu | Một phần |
| Hóa đơn đầu vào P60 `purchase-invoice` (G5-3) | — | 3/3 | — | — | Nhánh P60 **đã loại**; chỉ còn 3 commit nhỏ (thuộc `tax-invoice`) trên `develop` | Một phần |
| Tài khoản kết chuyển (G3-3) | 2/3 | 2/7 | 2/3 | 14/43 | Hỗ trợ–đồng sở hữu (FE) | Một phần |
| Import Excel đối tượng chi phí DEV-055 (G3-5) | 1/4 | 3/12 | 1/7 | 2/39 | Hỗ trợ | Một phần |
| Lõi chứng từ dùng chung `slip-common` (G2) | 3/18 | 18/91 | 5/19 | 5/152 | Hỗ trợ (đóng góp ở service) | Một phần |
| Thu tiền gửi và liên quan (G4-5) | — | 4/25 | 1/2 | 18/142 | Hỗ trợ | Một phần |
| Ghi tăng / phân bổ CP / sổ CCDC (G6-2, G6-3) | 4/15 | 4/35 | — | 9/130 | Hỗ trợ (sửa nhỏ) | Một phần |
| Số dư đầu kỳ (G3-4) | — | — | — | 3/83 | Hỗ trợ (sửa lỗi ngoại tệ) | Một phần |

Ghi chú: các con số `tổng` của FE rất lớn ở một số mảng (ví dụ 130 ở nhóm CCDC khác, 142 ở nhóm thu tiền gửi) vì nhiều người cùng chỉnh các file dùng chung; tỷ lệ thấp ở đó **không** phản ánh đóng góp yếu mà phản ánh phạm vi nhóm gộp rộng.

---

## 5. Chi tiết các mảng chủ đạo

### 5.1 Điều chuyển CCDC (ACTO10200000 và danh sách ACTO20250000) — chủ đạo end-to-end
- **Bằng chứng git.** 83 commit trên 4 repo: proto 3, service 30, BFF 10, FE 31 + 9 (danh sách). Khoảng 7.100 dòng source/test thêm ở service (test ≈ 4.200), 5.550 dòng FE (+ 2.230 màn danh sách).
- **Phạm vi.** 13 RPC proto = 13 `@GrpcMethod`, 15 route BFF, màn nhập liệu (header, tab dòng điều chuyển, tab phân bổ, picker CCDC và bộ phận) và màn danh sách (lọc theo ngày, lưới 2 tab, xóa nhiều, xuất Excel).
- **Nhịp làm việc.** Toàn bộ vòng đời (tạo, xem/sửa, xóa, trước/sau, tìm kiếm danh sách, phân bổ) được dựng trong 22–23/10, riêng 23/10 có 26 commit; sau đó 2 đợt hoàn thiện: tên bộ phận (29/10) và danh sách điều chuyển (17–18/11).
- **Quyết định kỹ thuật/nghiệp vụ thể hiện trong commit và ghi chú dự án:**
  - **S16 (tồn kho khi Sửa):** commit ngày 23/10 cho thấy đã chuyển qua lại: "S16 stock on edit counts the slip's own lines like legacy (switch…)" rồi "S16 – leave the edited slip out of the stock again so it can be…". Kết quả hiện tại là loại chính chứng từ đang sửa (hằng `EXCLUDE_EDITED_SLIP_FROM_STOCK`), lệch có chủ đích so với legacy, do bạn chốt sau khi thử Sửa chứng từ thật gặp `TRANS_QTY_EXCEEDS_TOTAL`.
  - **Tên bộ phận (phương án C):** commit 29/10 "accept a department that AC_ORGZT_T lacks under the picker's name" và `withServerNames`; bạn chốt ngày 28/10.
  - **R25** (tỷ lệ phân bổ cộng đủ 100 trên mỗi CCDC), **R20** (chứng từ phát sinh sau) và quy tắc **R10/R12/R14–R17** được mã hóa ở cả validator service và FE.
- **Chất lượng.** Khoảng 152 test BE trên 14 file `tool-transfer*.spec.ts`, cộng 12 file test FE thuần; đã được xác nhận ở giai đoạn 01 là tính năng duy nhất đạt "Hoàn chỉnh (đã xác minh)".
- **Còn nợ (từ giai đoạn 01).** Audit log (Constitution IV) hoãn có chủ đích, release gate T092; bảng "Lệch parity" ở `plan.md` ghi 14 chỗ khác legacy có chủ đích.

### 5.2 Tiền gửi có kỳ hạn — Thu tiền gửi lãi suất / tất toán (spec sprint 8) — chủ đạo end-to-end
- **Bằng chứng git.** 31 commit trong 10–20/11: proto 2, service 13, BFF 1, FE 15. Service +7.150 dòng, test +3.776 (≈ 53% là test). FE +5.130, test +1.185.
- **Phạm vi.** Tạo/sửa/đổi ngày/xóa phiếu tất toán (lưu như B10 với `IN_OUT_CD='17'`, màn ảo `B10T`), picker sổ đang gửi, tính lãi (kể cả tất toán trước hạn), journal 80410/80420, sổ khai báo đầu kỳ (migration `AC_OPN_ACC_TERM_DEPOSIT_DETAIL_T`), điểm vào từ dropdown "Thu tiền gửi" của danh sách thu/chi tiền gửi.
- **Quyết định đáng chú ý.** Bạn chốt (10/11) giữ B10 + `B10T`, **không** tạo `SLIP_TYPE` mới; kế hoạch yêu cầu gom nhận diện phiếu vào helper (`isTermDepositSettlement`, `settlementSlipPredicate`, `TERM_DEPOSIT_SETTLEMENT_SLIP_TYPE`) để đổi sau với chi phí thấp — các helper này **có trong code** (giai đoạn 01 đã kiểm chứng). Quyết định phạm vi MR: commit 11/11 "drop settlement migration from this MR for now", sau đó đổi số và đưa lại ngày 12/11 (xem §7).
- **Tuân thủ spec.** Thông điệp commit trích dẫn mã yêu cầu (`FR-024` từ chối đổi ngày làm đổi số ngày tính lãi; `FR-016a` xác nhận tất toán trước hạn).
- **Còn dở (giai đoạn 01).** Hai dạng `AC_TERM_DEPOSIT_T`, thiếu trong DDL mẫu, `?termDeposit=1` chỉ đọc, `settlement_slip_no` mới chỉ đọc; trạng thái migration trên `develop` cần xác nhận.

### 5.3 Chi tiền gửi và Danh sách thu/chi tiền gửi (ACBK10250000, ACRP53100000) — đồng sở hữu
- **Bằng chứng git.** Chi tiền gửi: 57 commit (service 10, FE 43, proto 3, BFF 1); danh sách thu/chi tiền gửi: 47 commit. FE `bank-payment` +10.459/−4.766 dòng: bản đầu 4.720 dòng (24/08) rồi **viết lại thành màn full-page** (05/09, khoảng 10 commit `refactor`/`feat`/`chore(bank-payment)` trong một ngày), sau đó 14/09 nối danh sách từ dữ liệu giả sang API thật.
- **Điểm kỹ thuật.** Khuôn View/Add/Edit áp dụng lại cho B10/B20/B40/B50 (05/10), popup lỗi lưu dùng chung (20/10), tự điền tên TK Nợ/Có (20/10), `CheckBankCashLedger` (05/10; client FE chưa được component nào gọi — giai đoạn 01).
- **Chất lượng/nợ.** 89 test BE cho Chi tiền gửi; Task 21 (E2E, đối soát legacy) chưa có bằng chứng; B50 và S70 mỏng test.

### 5.4 Hóa đơn đầu vào — đồng sở hữu
- **`purchasing-invoice` (DEV-185, đã merge).** Commit lớn nhất service (01/10, 4.729 dòng, 22 file) và FE (3.556 dòng, 31 file); danh sách hóa đơn có **xóa nhiều loại phiếu** qua RPC `DeletePurchasingInvoiceList` điều phối tới 6 service sở hữu (02/10); **embed pattern**: mở P30/P50/P60/C40/B40 và E10 ngay trong danh sách thay vì chuyển trang (01/10, 27/10); lý do chặn xóa cụ thể hiển thị ở danh sách và chi tiết (19/10, 29/10).
- **`purchase-invoice` P60 (nhánh `feature/purchase-invoice-p60`, 28–29/09): đã loại khỏi đóng góp theo quyết định của bạn** (nhánh bị bỏ; 37 commit không được tính vào bất kỳ con số nào). Trên `develop`, `purchase-invoice` vẫn là "structural port" chưa có journal (giai đoạn 01 ghi đúng), nên hóa đơn đầu vào đang dùng được trên `develop` là `purchasing-invoice` (DEV-185).
- **Tài liệu.** 7 commit spec ở `acc-spec-kit` (23–28/09): spec Hóa đơn đầu vào và danh sách, câu hỏi/đáp với BA, thiết kế và kế hoạch triển khai. **Lưu ý:** ledger SDD của kế hoạch này (`acc-spec-kit/.superpowers/sdd/plan/progress.md`) gắn với đúng nhánh P60 đã bỏ; spec và Q&A với BA vẫn là tài liệu nghiệp vụ hợp lệ, nhưng phần "kế hoạch triển khai" nên được hiểu là của hướng đã bỏ và cần bạn quyết định có dùng trong CV hay không.

### 5.5 Danh sách ghi giảm / điều chỉnh CCDC (ACTO20350000, ACTO20300000) — chủ đạo (ghi giảm), đồng sở hữu (điều chỉnh)
- 20–25/11: màn danh sách + RPC list/lines/delete-many có xem trước cho cả hai (kể cả **giới hạn lô xóa 500** và **tính lại `OUT_PRE` một lần cho mỗi CCDC** khi xóa lô, 24/11), kiểm tra "năm tài chính đầu tiên" (MSG_10550), định dạng số lượng theo cấu hình tenant (env).
- Test: ghi giảm +955 dòng test service, điều chỉnh +1.180; FE +703 và +699. **Lưu ý:** RPC danh sách ghi giảm ở `acc-proto` nằm trên nhánh `feat/danh-sach-ghi-giam-ccdc`, chưa vào `develop` (§7).

### 5.6 Chi tiết phát sinh TK theo chỉ tiêu thống kê (DEV-226, ACRP80300000) — chủ đạo ở proto/service/BFF
- Giao đủ 4 tầng trong **một ngày (08/10)** kèm hỗ trợ double-click mở chứng từ, tài liệu ở `acc-spec-kit` (09/10); sau đó FE chỉnh picker (tài khoản chỉ lấy lá, bộ phận lấy từ COM), mở được chứng từ A30/M40 (25/11), định dạng số kiểu legacy (26/11).
- Test: service 0 dòng test (giai đoạn 01: "2 màn sổ chi tiết không có test service"). Còn mở: control `queryDate` ở FE lệch FR-008 của spec (giai đoạn 01).

### 5.7 Các phần nền và hỗ trợ
- **Tài khoản kết chuyển (DEV-019), 07–10/2026:** màn FE nhiều vòng chỉnh sửa (14 commit), xuất Excel, tìm kiếm; service/BFF/proto mỗi tầng 2 commit. Không có test (0).
- **Import Excel đối tượng chi phí (DEV-055), 06–10/08:** commit ở 4 repo và tài liệu kế hoạch; phần khung import dùng chung nằm ở `clt-common-fe` (không phải của bạn). Trong FE bạn thêm `MultiSearchInput` và `CommonMultiPickerModal` (12/08).
- **Cấu hình kế toán (DEV-010)** được dựng ngày 15/07 rồi **gỡ** ngày 13/08 ("remove accounting configurations", chạm cả `com-service`) — một hướng đã thử và rút lại.
- **`slip-common` (service 18/91):** guard chênh lệch tỷ giá và âm quỹ tiền gửi (21/08), khối thuế GTGT đầu vào cho phiếu chi, tham số mặc định theo loại phiếu; tách `inRolledBackSavepoint` về `SlipBlockRepository` (23/11); "give each dataError entry its own message" (17/11, **nhánh backup chưa merge**).
- **Sửa lỗi/đánh bóng:** nhóm bug 070–079 (08/2026), 300, 305, 327, 329, 481, 700; số dư đầu kỳ ngoại tệ (27/11); `warehouse`, `chart-of-accounts`, validate bắt buộc TK ở kết chuyển lãi lỗ.

---

## 6. Thực hành kỹ thuật thể hiện trong lịch sử commit

| Thực hành | Bằng chứng |
|---|---|
| Giao hàng đủ 4 tầng cho mỗi tính năng, đúng thứ tự phụ thuộc | Mỗi mảng ở §5 có commit ở proto → service → BFF → FE; quy trình bump proto qua changeset (39 commit bump/changeset) |
| Test đi cùng code ở backend | Service: test thêm 17.977 so với source 19.397; 48/51 commit `feat` có file test; 75/113 commit chạm file test |
| Spec-driven | Thông điệp trích dẫn `FR-xxx`, `R25`, `MSG_xxxx`; 14 commit ở `acc-spec-kit`, 27.548 dòng tài liệu (chi tiền gửi, hóa đơn đầu vào, DEV-226, DEV-238 điều chuyển CCDC, kế hoạch import cost-object) |
| Tái sử dụng hơn sao chép | Embed pattern, bản đồ tên bộ phận COM dùng chung giữa tool-transfer và tài sản cố định (29/10), `deleteOneSlip` dùng chung (20/11), `formatQuantity` dùng chung (25/11), helper `force-retry` cho xóa |
| Kiểm soát phạm vi MR | Gỡ migration khỏi MR rồi đưa lại (11–12/11); rút DEV-010 |
| Phản hồi từ review | Các commit "address review findings" và mã I7/C2 nằm trong nhánh P60 đã loại, nên **không** dùng làm bằng chứng |
| Quan tâm trải nghiệm nhập liệu | Nhiều commit về con trỏ rời ô trống bắt buộc, tên ô thiếu khi Save, gợi ý lý do chặn xóa cụ thể, khôi phục bộ lọc khi mở/đóng tab |
| Viết lại khi cần | FE `bank-payment` viết lại full-page; FE xóa 11.439 dòng (so với 40.145 thêm) |

**Lưu ý trung thực về chất lượng thông điệp commit.** 15 / 36 / 25 / 69 commit (proto / service / BFF / FE) không theo quy ước `feat/fix/…`, và nhiều thông điệp ngắn như "recheck", "update message", "fix bug 071". Điều này không ảnh hưởng chức năng nhưng làm bằng chứng từ git kém rõ hơn.

---

## 7. Phần việc chưa vào `develop` (đến lần fetch 2026-11-27)

Sau khi loại nhánh P60, chỉ còn khoảng **12 commit** của bạn nằm ngoài `origin/develop` (so với 424 commit; đã khử trùng lặp):

| Nhánh | Repo | Commit | Thời điểm | Nội dung |
|---|---|---|---|---|
| `fix/bug` | FE | 3 | 27/11 | Số dư đầu kỳ ngoại tệ (nhánh làm việc hiện tại của acc-fe, đang đi trước `develop` 3 commit) |
| `feat/danh-sach-ghi-giam-ccdc` | proto | 1 | 23/11 | RPC danh sách ghi giảm CCDC |
| `DEV-133` | service, BFF | 2 | 10/09 | Khung cơ bản |
| `backup/slip-common-dataerror-message` | service, FE | 2 | 17/11 | Mỗi lỗi `dataError` có thông điệp riêng |
| `feat/other-slip-list-embed-e10` · `feat/term-deposit-settlement` · `feature/tool-transfer-dept-names-from-com` · `fix/bug-481-…` | FE | 3–4 | 27/10–12/11 | Chỉnh nhỏ |
| `origin/feature/DEV-185` | BFF | 1 | 01/10 | bump proto |

**Cần lưu ý:**
- Trong danh sách trên chỉ có **một mục đáng kể về nghiệp vụ**: RPC danh sách ghi giảm CCDC ở proto (`feat/danh-sach-ghi-giam-ccdc`) và nhánh `fix/bug` hiện tại. Phần còn lại là việc nhỏ hoặc nhánh sao lưu.
- Có thể một số commit đã được đưa vào `develop` theo cách khác (squash, cherry-pick với thông điệp khác); script chỉ khử trùng lặp theo (email, thời điểm, thông điệp). Hãy `git fetch` rồi chạy lại nếu cần số chính xác.

---

## 8. Những điều git KHÔNG cho phép kết luận

1. **Số commit/dòng code không bằng giá trị hay độ khó.** Nhiều dòng là FE grid, i18n, test; commit lớn không đồng nghĩa phức tạp. Tỷ lệ sở hữu theo commit chỉ là chỉ số thô.
2. **Phần AI hỗ trợ không thấy trong git.** Workspace cho thấy quy trình có AI/subagent (ledger SDD ở `.superpowers/sdd/`, kế hoạch `superpowers`, `screen-analyzer`; bạn cũng từng yêu cầu không thêm trailer `Co-Authored-By`). Vì vậy **số dòng nên được hiểu là "thiết kế, chỉ đạo, kiểm chứng và chốt quyết định", không phải năng suất gõ tay.** Bạn đã quyết định **nêu rõ quy trình AI-assisted như một điểm mạnh** trong CV; mô tả đó cần trung thực về vai trò của bạn (thiết kế, chỉ đạo, kiểm chứng, chốt quyết định) và không quy số dòng thành năng suất gõ tay.
3. **Không thấy được hoạt động review, mentoring, họp với BA/PO, điều tra lỗi không để lại commit.** Chỉ có 7 merge commit do bạn tạo (service 2, BFF 1, FE 4), nên không thể kết luận vai trò reviewer/maintainer.
4. **Vai trò chính thức** (trưởng nhóm, kỹ sư chính, được giao việc hay tự chọn) không có trong dữ liệu.
5. **Mục tiêu/giao việc**: mã ticket chỉ xuất hiện trong ít commit (DEV-010, 019, 027, 055, 093, 133, 185, 186, 226; BUG-074, 076, 655), nên không thể dựng lại backlog đầy đủ. Ý nghĩa từng mã được suy từ nội dung commit, chưa có tài liệu quản lý dự án xác nhận.
6. **Kết quả sử dụng thực tế** (số người dùng, lỗi trên production, phản hồi khách hàng) không có.
7. **Tác động đến người khác** (ví dụ các màn người khác dựa trên khuôn bạn dựng) chỉ suy ra gián tiếp, chưa đo.

---

## 9. Quyết định đã nhận và câu hỏi còn mở

**Đã trả lời (2026-11-29):**
1. Commit `Hao NH <hao.nh@clv.local>` ở `clt-common-fe` **là của bạn** → đã tính vào số liệu.
2. Nhánh `feature/purchase-invoice-p60` **bỏ** → đã loại 37 commit khỏi mọi con số (nhánh vẫn còn trong repo, chưa xóa).
3. Quy trình AI-assisted **được nêu rõ như một điểm mạnh** trong CV (giai đoạn 03).

**Còn mở (cần cho giai đoạn 03, có thể trả lời sau):**
4. **Vai trò:** bạn được giao hay tự nhận từng mảng sau: Điều chuyển CCDC, Tiền gửi có kỳ hạn, Ghi giảm/Điều chỉnh CCDC, DEV-226? Có BA/PO riêng cho từng mảng không (không cần tên)?
5. **Quy mô sử dụng thực tế:** tính năng nào đã lên UAT/production? Có số liệu (số tenant, số chứng từ) dùng được không? Nếu không có, CV sẽ chỉ nêu quy mô code/test.
6. **Việc ngoài git:** review MR cho người khác, hướng dẫn thành viên, họp với BA/khách hàng, xử lý sự cố — có việc nào nên đưa vào không? CV sẽ chỉ ghi những gì bạn xác nhận.
7. **Mã ticket:** DEV-010, 019, 027, 055, 093, 133, 185, 186, 226, 238 tương ứng chính xác những công việc nào (để gọi đúng tên chức năng)?

---

## Phụ lục — Phương pháp tái lập số liệu

- Thu thập: `git log --exclude=refs/stash --all --no-merges --numstat --format=@@%H|%ae|%an|%aI|%s` trên từng repo; khử trùng lặp theo (email, ngày tác giả, thông điệp); `origin/develop` dùng làm mốc "đã merge".
- Gán commit vào module bằng đường dẫn file: service `src/domains/<x>/` hoặc tên repository; BFF `src/presentations|domains/<x>/`; FE `src/features/accounting/<x>/` hoặc `services/api|hooks/<x>`; proto `src/app/acc/<x>/`. File nằm ngoài các quy tắc này gom vào "(other)/(infra)/(fe-shared)" và không đưa vào bảng §4.
- Hạng và tỷ lệ tính theo email tác giả (không phải tên hiển thị); tài khoản CI được nhận diện bằng email chứa `saas-ci`.
- Script nằm trong thư mục tạm của phiên làm việc và chưa được lưu vào repo.
