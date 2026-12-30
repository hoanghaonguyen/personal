# CV_PROJECT_SECTION — Mục dự án CLT Office cho CV

> Giai đoạn 03. Dựa trên `../00-project-context/`, `../01-feature-analysis/FEATURE_ANALYSIS.md`, `../02-contribution/CONTRIBUTION_ANALYSIS.md`.
> Ngày: 2026-11-29. **Mọi con số ở đây đều truy được về các tài liệu trên** (bảng ở §4). Chỗ nào chưa có xác nhận của bạn được đánh dấu `[CẦN ĐIỀN]`.

## Cách dùng

- §1 là bản **tiếng Anh** (thường dùng cho CV kỹ sư phần mềm), §2 là bản **tiếng Việt** cùng nội dung. Chọn một bản, không cần cả hai.
- §3 là các bản rút gọn (3 gạch đầu dòng, 1 câu) cho CV 1 trang hoặc LinkedIn.
- §4 là bảng bằng chứng (không đưa vào CV, dùng khi trả lời phỏng vấn).
- §5 liệt kê những điều **không nên ghi**, và §6 là các chỗ cần bạn điền.
- Nguyên tắc con số: dùng số làm tròn có thể kiểm chứng; không quy số dòng thành năng suất; không nêu kết quả kinh doanh vì chưa có số liệu.

---

## 1. English version

**CLT Office — Accounting Module (multi-tenant SaaS ERP)** · `[Company name — CẦN ĐIỀN]` · Jul 2026 – present
**Role:** Full-stack Software Engineer `[CẦN XÁC NHẬN chức danh chính thức]` · **Team:** `[CẦN ĐIỀN số người/vai trò]`

Migration of a legacy WinForms / SQL Server accounting system (~420 screens, business logic in stored procedures) to a multi-tenant web platform, preserving accounting behavior and table structure for parity. Scale of the codebase: 125 gRPC service domains, ~690 RPCs, 120+ React feature modules, 8 spec sprints.

**Tech stack:** TypeScript · NestJS 11 (gRPC microservices + REST BFF) · React 19, Vite, Ant Design 6, TanStack Query · PostgreSQL (schema-per-tenant, SQL) · Protocol Buffers (buf, ts-proto) · Jest / Vitest · Claude Code (spec-driven, AI-assisted development)
*(The wider platform also uses Kafka, GitLab CI and Docker; they are not listed above because they are outside this role's commits.)*

**Contributions**
- Delivered features end-to-end across four repositories (proto → gRPC service → REST BFF → React UI) for the accounting domain: tool/instrument transfers, term-deposit settlement, tool disposal and adjustment lists, a statistical-indicator ledger report, bank payments and deposit ledger, and purchasing invoices. About 420 non-merge commits (97% merged to the main branch) over 4.5 months, ranking first by commit count among 16 contributors in the service repository.
- Was the primary author of the **Tool Transfer** module (≥ 83% of commits in every layer): 13 RPCs, 15 REST routes, stock-availability rules, per-tool cost-allocation validation (rates must total 100%), later-document checks, and edit/delete with previews. Backed by ~150 backend tests; the only module in the feature audit rated fully complete.
- Designed and built **term-deposit settlement and interest receipt** (≥ 76% of commits per layer): interest calculation including early settlement, journal posting, opening-balance deposits, and edit/re-date/delete flows. Reused the existing slip type behind isolated helpers so a dedicated slip type can be introduced later at low cost.
- Built **list screens with bulk delete and preview** for tool disposal, tool adjustment and tool transfer (list + delete-many RPCs with dry-run preview, batch caps and stable sorting), and applied an **embedded-slip pattern** so list screens open related vouchers in place instead of navigating away.
- Translated legacy stored-procedure rules (numbered business rules and message codes) into typed validation on both server and client, and documented deliberate deviations from legacy behavior in the plan (e.g., 14 documented deviations for Tool Transfer) so product owners could decide on them.
- Wrote tests alongside features: in the service repository, 48 of 51 feature commits include tests and added test code is ~93% of added source code (~18k lines of tests).
- Worked **spec-driven and AI-assisted**: used Claude Code with Spec Kit and a Superpowers-style workflow (task briefs → implementer and reviewer sub-agents → human review and commit) to analyze legacy screens, produce specs and implementation plans, and implement across repositories, while keeping design decisions, validation of business rules, and final review as human responsibilities. Authored specs and plans for several features (about 14 commits in the spec repository).

---

## 2. Bản tiếng Việt

**CLT Office — Phân hệ Kế toán (ERP SaaS đa tenant)** · `[Tên công ty — CẦN ĐIỀN]` · 07/2026 – nay
**Vai trò:** Kỹ sư phần mềm Full-stack `[CẦN XÁC NHẬN chức danh chính thức]` · **Quy mô nhóm:** `[CẦN ĐIỀN]`

Di trú hệ thống kế toán cũ (WinForms / SQL Server, khoảng 420 màn hình, nghiệp vụ nằm trong stored procedure) sang nền tảng web đa tenant, giữ nguyên nghiệp vụ và cấu trúc bảng để đảm bảo tương đương (parity). Quy mô codebase: 125 domain gRPC service, khoảng 690 RPC, hơn 120 module feature React, 8 sprint đặc tả.

**Công nghệ:** TypeScript · NestJS 11 (gRPC microservice + REST BFF) · React 19, Vite, Ant Design 6, TanStack Query · PostgreSQL (schema theo tenant, SQL) · Protocol Buffers (buf, ts-proto) · Jest / Vitest · Claude Code (phát triển theo spec, có AI hỗ trợ)
*(Nền tảng còn dùng Kafka, GitLab CI và Docker; không liệt kê ở trên vì nằm ngoài phần commit của vai trò này.)*

**Đóng góp**
- Giao tính năng xuyên suốt 4 repo (proto → gRPC service → REST BFF → giao diện React) cho nghiệp vụ kế toán: điều chuyển công cụ dụng cụ, tất toán tiền gửi có kỳ hạn, danh sách ghi giảm/điều chỉnh CCDC, báo cáo chi tiết phát sinh theo chỉ tiêu thống kê, chi tiền gửi và danh sách thu/chi tiền gửi, hóa đơn đầu vào. Khoảng 420 commit (97% đã vào nhánh chính) trong 4,5 tháng; đứng đầu về số commit trong 16 người đóng góp ở repo service.
- Là tác giả chính của module **Điều chuyển CCDC** (≥ 83% commit ở mọi tầng): 13 RPC, 15 route REST, quy tắc tồn kho, kiểm tra tỷ lệ phân bổ chi phí theo từng CCDC (tổng 100%), kiểm tra chứng từ phát sinh sau, sửa/xóa có xem trước. Có khoảng 150 test backend; là module duy nhất trong đợt rà soát tính năng đạt mức hoàn chỉnh.
- Thiết kế và xây dựng **tất toán tiền gửi có kỳ hạn và thu lãi** (≥ 76% commit mỗi tầng): tính lãi (gồm tất toán trước hạn), hạch toán, sổ tiền gửi đầu kỳ, sửa/đổi ngày/xóa phiếu. Dùng lại loại phiếu hiện có thông qua các helper tách biệt để có thể bổ sung loại phiếu riêng sau này với chi phí thấp.
- Xây dựng **màn danh sách có xóa nhiều và xem trước** cho ghi giảm, điều chỉnh và điều chuyển CCDC (RPC list + delete-many có chế độ xem trước, giới hạn lô, sắp xếp ổn định), và áp dụng **mẫu mở chứng từ nhúng** để mở chứng từ liên quan ngay trong danh sách thay vì chuyển trang.
- Chuyển các quy tắc trong stored procedure legacy (quy tắc đánh số và mã thông báo) thành validation có kiểu ở cả server và client, và ghi lại các điểm cố ý khác legacy trong kế hoạch (ví dụ 14 điểm lệch có chủ đích ở Điều chuyển CCDC) để chủ sản phẩm quyết định.
- Viết test cùng với tính năng: ở repo service, 48/51 commit tính năng có kèm test; dòng test thêm bằng khoảng 93% dòng source thêm (khoảng 18 nghìn dòng test).
- Làm việc **theo spec và có AI hỗ trợ**: dùng Claude Code cùng Spec Kit và quy trình kiểu Superpowers (brief từng task → sub-agent thực thi và sub-agent review → người review và commit) để phân tích màn hình legacy, viết spec và kế hoạch triển khai, rồi triển khai xuyên repo; các quyết định thiết kế, kiểm chứng quy tắc nghiệp vụ và review cuối do con người đảm nhiệm. Đã viết spec/kế hoạch cho nhiều tính năng (khoảng 14 commit ở repo spec).

---

## 3. Bản rút gọn

**Ba gạch đầu dòng (EN):**
- Built accounting features end-to-end (proto → NestJS gRPC service → REST BFF → React) for a legacy-to-web ERP migration: ~420 commits in 4.5 months, 97% merged, first by commit count among 16 contributors in the service repo.
- Primary author of the Tool Transfer module (13 RPCs, 15 routes, ~150 backend tests) and of term-deposit settlement (interest, journal posting, edit/delete flows).
- Spec-driven, AI-assisted workflow (Claude Code, Spec Kit, sub-agent implement/review loop) with tests shipped alongside features (48/51 service feature commits include tests).

**Ba gạch đầu dòng (VI):**
- Xây dựng tính năng kế toán xuyên suốt (proto → NestJS gRPC → REST BFF → React) cho dự án di trú ERP từ desktop lên web: khoảng 420 commit trong 4,5 tháng, 97% đã merge, đứng đầu số commit trong 16 người ở repo service.
- Tác giả chính module Điều chuyển CCDC (13 RPC, 15 route, khoảng 150 test backend) và tất toán tiền gửi có kỳ hạn (tính lãi, hạch toán, sửa/xóa).
- Quy trình theo spec và có AI hỗ trợ (Claude Code, Spec Kit, vòng thực thi/review bằng sub-agent), test đi kèm tính năng (48/51 commit tính năng ở service có test).

**Một câu (LinkedIn/summary):** Full-stack engineer on a legacy-to-web accounting ERP migration, delivering features end-to-end from gRPC contracts to React UI with a spec-driven, AI-assisted workflow.

---

## 4. Bảng bằng chứng (không đưa vào CV)

| Khẳng định trong CV | Con số / sự kiện | Nguồn |
|---|---|---|
| ~420 commit, 97% đã merge, 4,5 tháng | 424 commit không merge ở 4 repo ACC; 412 vào `origin/develop`; 14/07 → 27/11/2026 (74 ngày có commit) | CONTRIBUTION §1, §2 |
| Hạng 1 trong 16 người ở repo service | 113 commit, người kế tiếp 87 | CONTRIBUTION §2 |
| Quy mô codebase 125 domain / ~690 RPC / 120+ module FE / 8 sprint | 125 service proto, 689 RPC; 123 thư mục feature FE; 8 sprint spec | PROJECT_OVERVIEW §3, MODULE_CATALOG §0 |
| Hệ thống legacy ~420 màn | 420 `.csproj`, 393 thư mục màn | PROJECT_OVERVIEW §1; kiểm chứng ở giai đoạn 00 |
| Điều chuyển CCDC: ≥ 83% mọi tầng, 13 RPC, 15 route, ~150 test, hoàn chỉnh | 3/3, 30/31, 10/12, 31/37 commit; 152 `it(`/`test(`; nhãn "Hoàn chỉnh (đã xác minh)" | CONTRIBUTION §4, §5.1; FEATURE_ANALYSIS G6-1 |
| Tỷ lệ phân bổ tổng 100, chứng từ phát sinh sau, sửa/xóa xem trước | R25, R20, preview/delete | CONTRIBUTION §5.1 |
| 14 điểm lệch có chủ đích | bảng "Lệch parity" trong `plan.md` | FEATURE_ANALYSIS G6-1 |
| Tất toán tiền gửi: ≥ 76% mỗi tầng; lãi, hạch toán, sửa/đổi ngày/xóa; dùng lại loại phiếu qua helper | 2/2, 13/17, 1/1, 15/17 commit; helper `isTermDepositSettlement`… có trong code | CONTRIBUTION §5.2; FEATURE_ANALYSIS G4-8, §2.5 |
| Danh sách có xóa nhiều + xem trước, giới hạn lô 500, sắp xếp ổn định | commit 17–25/11 | CONTRIBUTION §5.5 |
| Mẫu mở chứng từ nhúng | commit 01/10 và 27/10 | CONTRIBUTION §5.4, §6 |
| Test: 48/51 commit feat có test; test ≈ 93% source; ~18k dòng test | 48/51; 17.977 / 19.397; service | CONTRIBUTION §1, §2 |
| ~14 commit spec | 14 commit ở `acc-spec-kit` | CONTRIBUTION §2 |
| Quy trình AI-assisted | ledger SDD (`.superpowers/sdd/`), Spec Kit (`acc-spec-kit/.specify`), `screen-analyzer` | CONTRIBUTION §8; PROJECT_OVERVIEW §4 |

---

## 5. Những điều KHÔNG nên ghi (git và tài liệu không chứng minh)

| Không ghi | Lý do |
|---|---|
| "Dẫn dắt nhóm", "tech lead", "kiến trúc sư hệ thống" | Không có bằng chứng về vai trò chính thức hay quyền quyết định kiến trúc nền tảng |
| "Thiết kế kiến trúc đa tenant / gRPC / Module Federation / pipeline CI" | Các thành phần nền tảng do nhiều người xây trước hoặc song song; commit của bạn ở COM/host-fe/deployment gần như bằng 0 (1 commit `com-service`, 1 commit `clt-common-fe`) |
| "Viết 66.000 dòng code" như năng suất cá nhân | Quy trình có AI hỗ trợ, nhiều dòng là lưới FE, i18n, test; số dòng không đo giá trị |
| Kết quả kinh doanh: "giảm X% thời gian", "Y khách hàng sử dụng" | Chưa có số liệu; chưa biết tính năng nào đã lên UAT/production |
| "Hóa đơn đầu vào P60" (`purchase-invoice`) | Nhánh đã bỏ; 37 commit bị loại khỏi đóng góp |
| "Tích hợp hóa đơn điện tử / ngân hàng (Firmbanking)" | Hệ mới chưa tích hợp; chỉ legacy có |
| "Reviewer / mentor" | Git chỉ cho thấy 7 merge commit, không có dữ liệu review |
| "Hoàn thiện / ổn định / đã kiểm thử đầy đủ" cho các mảng khác ngoài Điều chuyển CCDC | Giai đoạn 01 xếp phần lớn là "Một phần": còn nợ test/TODO/spec (ví dụ tiền gửi có kỳ hạn còn việc dở về migration và `?termDeposit=1`) |
| "Tính năng trên production" | Chưa xác nhận |

**Lưu ý trung thực cho phần AI-assisted.** Tiêu chí của bạn là nêu rõ như một điểm mạnh; điều đó mạnh nhất khi đi kèm phần *con người chịu trách nhiệm* (quyết định thiết kế, kiểm chứng quy tắc nghiệp vụ, review cuối). Bản ở trên đã viết theo hướng này. Nếu phỏng vấn, hãy chuẩn bị ví dụ cụ thể: quyết định S16 của Điều chuyển CCDC (đổi qua đổi lại sau khi thử chứng từ thật), phương án C về tên bộ phận, quyết định giữ B10/`B10T` thay vì tạo loại phiếu mới.

---

## 6. Những chỗ cần bạn điền hoặc xác nhận

1. **Tên công ty** và **chức danh chính thức** (mình dùng "Full-stack Software Engineer" vì commit trải đủ 4 tầng; thay nếu khác).
2. **Quy mô nhóm** (git chỉ cho biết 16–18 người có commit mỗi repo, đã gồm tài khoản CI; chưa biết đội phát triển ACC thực tế có bao nhiêu người).
3. **Có thể nêu "ai giao việc"** không (vai trò chủ động hay được giao từng mảng): ảnh hưởng đến việc dùng động từ "designed/led" so với "implemented".
4. **Quy mô sử dụng thực tế** (UAT/production, số tenant, số chứng từ): nếu có, thêm một gạch đầu dòng kết quả; nếu không, giữ nguyên bản hiện tại.
5. **Việc ngoài git** (review MR, hướng dẫn thành viên, họp với BA/khách hàng, xử lý sự cố): nếu có bằng chứng, thêm vào.
6. **Mã ticket** DEV-010, 019, 027, 055, 093, 133, 185, 186, 226, 238 tương ứng chính xác công việc nào, nếu muốn nhắc tên trong CV.
7. **Ngôn ngữ CV cuối cùng** (EN hay VI) và độ dài (1 trang hay 2 trang) để mình cắt gọn phù hợp.
