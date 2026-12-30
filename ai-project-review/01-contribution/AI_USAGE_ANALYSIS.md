# AI_USAGE_ANALYSIS – Quá trình sử dụng công cụ AI của Hao Nguyen trong dự án SaaS Factory

> Ngày phân tích: 2026-12-19. Phạm vi: các repo thuộc SAAS_Internal (trừ `Accounting`, `clt-com`, `infoplus_accounting`), giai đoạn 11/2025 → 05/2026.
> **[ĐX]** = có bằng chứng trên máy/git; **[GĐ]** = suy luận (thường từ việc trùng ngày + trùng chủ đề), cần bạn xác nhận.
> Chỉ đọc metadata, tiêu đề và vài dòng đầu của file kế hoạch AI. Không đọc nội dung hội thoại chi tiết, không ghi secret.

---

## 1. Tóm tắt

| Giai đoạn | Công cụ chính | Cách dùng | Bằng chứng |
|---|---|---|---|
| 12/2025 | **Google Antigravity** (Gemini, agent IDE) | Tự học/thực hành: React+Vite login, NestJS + TypeORM CRUD, Webix dashboard, refactor file Webix 1.878 dòng | `~/.gemini/antigravity/brain/*` (5 kế hoạch, 12–17/12/2025) [ĐX] |
| 03/2026 | **Google Antigravity** | Code review, phân tích nguyên nhân lỗi (RCA), lập `implementation_plan.md` / `task.md` / `walkthrough.md` cho các bug MRP (Java/MyBatis) | ~35 thư mục `brain` từ 03/03 đến 27/03/2026, khớp ngày commit MRP [ĐX + GĐ] |
| 03/2026 → 05/2026 | **Cursor** (Agent/Composer + Tab) | Sinh code trực tiếp cho FE/BFF/service/proto; có rules cấp workspace; plan mode | `~/.cursor` (từ 20/03/2026), workspaceStorage (SAAS_Internal, `MRP-old`, `saas-mrp-bff`), `ai-code-tracking.db` [ĐX] |
| 04–05/2026 | **Cursor Rules + spec** | Quy tắc cho agent (`saas-agent-discipline.mdc`, `saas-monorepo-boundaries.mdc`, `saas-fe-styling.mdc`), bộ spec `proposal/design/tasks.md` | `SAAS_Internal/.cursor/rules/` (tạo 16/04 và 06/05/2026) [ĐX], tác giả chưa rõ [GĐ] |
| 05/2026 | AI để trace luồng legacy | `chat-trace-outbound-api.md` (26/05/2026): trace `validateDataOutAcc` / `updateActOutbound` WMS → MRP → MES | File ở gốc workspace, văn phong hội thoại AI ("Đính chính: trong câu trả lời trước tôi nói…") [ĐX] |

Không tìm thấy dấu vết AI trong git: không có `Co-Authored-By`, không có từ khóa AI trong commit message, không repo nào track `.cursor/`, `CLAUDE.md`, `AGENTS.md` [ĐX]. Vì vậy **phân tích AI hoàn toàn dựa trên dữ liệu cục bộ trên máy**, không phải trên git.

## 2. Số đo định lượng từ Cursor (`~/.cursor/ai-tracking/ai-code-tracking.db`, bảng `scored_commits`) [ĐX]

Cursor tự chấm 43 commit trong các repo mở bằng Cursor, khoảng 06/04 → 22/05/2026. Tôi đã đối chiếu từng hash với git để lấy tác giả:
- 4 commit thuộc dự án SAMIL/WebCash (ngoài phạm vi) → bỏ.
- 8 commit của người khác (`dai.ho`, `nam.nguyenhoang`, `duy.ngo`, `bao.phan`) được chấm do pull về máy bạn → bỏ.
- Còn lại là commit của bạn (`hao.nh@cyberlogitec.com` và `hao.nh@clv.local`). Sau khi gộp bản sao (rebase/cherry-pick) còn **15 commit logic** (không tính 2 commit protobuf chủ yếu là file sinh).

| Commit (logic) | Repo | Dòng thêm | Agent (Composer) | Tab | Gõ tay |
|---|---|---|---|---|---|
| add unsaved changes popup | saas-sy-fe | 212 | 195 | 0 | 0 |
| user update specification detail information | saas-sy-fe | 37 | 21 | 0 | 0 |
| fix bug product entry bom (×3) | saas-mrp-fe | 116 | 114 | 1 | 1 |
| show COs with MRP approved | saas-mrp-fe | 46 | 44 | 0 | 0 |
| get material with CO selected (FE/BFF/service) | 3 repo | 128 | 128 | 0 | 0 |
| fix select only one CO | saas-mrp-fe | 10 | 9 | 0 | 0 |
| show list material same supplier | saas-mrp-fe | 14 | 14 | 0 | 0 |
| change title export | saas-wms-service | 25 | 25 | 0 | 0 |
| rename column (×3 nội dung khác nhau) | saas-wms-service | 347 | 340 | 0 | 1 |
| **Tổng** | | **≈935** | **≈890 (~95%)** | **1** | **2** |

Phần còn lại (~40 dòng) là dòng trống hoặc không phân loại. Hai commit protobuf (`add field coNoList`, `add mtrl_seq`): ~2 dòng proto do agent viết, phần còn lại là code sinh tự động.

**Cách đọc số này:**
- Trong khoảng 16/04 → 21/05/2026, gần như toàn bộ code bạn commit **được sinh bởi Cursor Agent**, gần như không gõ tay. Bạn đóng vai **người chỉ đạo, kiểm duyệt và tích hợp**: chọn yêu cầu, chấp nhận hoặc từ chối diff, test thủ công, commit.
- "Human lines = 0" **không** có nghĩa là bạn không làm gì. Việc đọc hiểu nghiệp vụ, so với legacy, viết prompt/plan, review diff, test UI và đổi hướng giải pháp đều không hiện trong số dòng.
- Cursor không chấm các commit ngoài cửa sổ trên, gồm 6bb9b34a/01943c28 (WMS import delivery, 21–25/05), 78dfb3ac (BFF error Excel), SSO 12/2025, COM 11/2025 và MRP 03/2026. Không suy ra tỉ lệ AI cho các commit đó.
- Rủi ro đo lường: Cursor có thể tính dòng bạn sửa tay sau khi agent sinh là "AI". v1 và v2 là hai cách tính khác nhau của Cursor (v2 luôn ≈100%).

## 3. Quy trình làm việc với AI đã quan sát được

### 3.1 03/2026 – Antigravity cho RCA + kế hoạch (stack MRP Java/MyBatis) [ĐX tiêu đề; GĐ liên kết với commit]
Các kế hoạch AI và commit của bạn trùng ngày, trùng chủ đề:

| Ngày | Kế hoạch AI (`brain/*/implementation_plan.md`, tiêu đề) | Commit liên quan |
|---|---|---|
| 03/03 | Code Review Report `saas-mrp-bff` + `code_review_saas_mrp_service.md` | (review, không có commit) |
| 04/03 | Fix NullPointerException `MaterialConsumptionGrpcService.getMaterialConsumption` (RCA) | chuỗi Material Consumption |
| 05/03 | Replace LEFT JOIN `adm_cnt` (bảng ở DB COM) bằng gọi gRPC `getCountryList` | `af150011` (06/03) – **đã kiểm chứng: commit này của bạn có sửa `adm_cnt`** [ĐX] |
| 05/03 | Fix coCd retrieval cho Customer Order popup | MGT_ORD_10/13 |
| 06/03 | Fix MaterialConsumption – Option A (bỏ lookup bảng COM không tồn tại trong DB MRP) | `af150011`, `de3a0ef9` |
| 06/03 | Fixing BOM History Trigger Error (trùng PK `bom_his_seq` ở `mrp_bom_his`) | [GĐ] |
| 08/03 | File Excel export `totalListPriceAdjustment` không mở được | [GĐ] |
| 10/03 | Fix JSON mapping cho Export API (chuẩn hóa camelCase) | `b759e48f`/`cf7d301a` cùng ngày |
| 11/03 | Fix API data mismatch `searchSubInvList` (FE↔BE thống nhất tên field) | `8a4dbdcf`, `7e5ae6ce` (waiting zone, 11/03) |

Mẫu làm việc: **AI phân tích nguyên nhân → bạn chọn phương án** (có các plan "Option A", có câu kiểu "Phương án của bạn hoàn toàn chính xác", cho thấy bạn tự đề xuất hướng và AI xác nhận) **→ AI lập task → triển khai → walkthrough**. Nhiều plan có `.resolved.N` (2–9 vòng sửa), tức là bạn lặp lại nhiều lần với AI chứ không chấp nhận ngay bản đầu.

### 3.2 04–05/2026 – Cursor Agent sinh code + rules kiểm soát chất lượng [ĐX]
- `.cursor/rules` ở gốc workspace (không nằm trong repo git nào), `alwaysApply: true`: diff tối thiểu, không refactor lan man, hàm ≤ 20 dòng, nesting ≤ 2, ≤ 3 tham số, cấm tên chung chung, cấm mẫu `map{A}To{B}` (mục "Naming discipline (ANTI-AI)"), không thêm package khi chưa duyệt, phân tầng FE/BFF/service nghiêm ngặt.
  → Đây là **dùng AI có kiểm soát**: đặt ràng buộc để agent không over-engineer.
- **Dấu vết các rules trong code**: các hàm nhỏ và tên kiểu `invGroupsFrom`, `mtrlTotalsFrom`, `pickUpRowsFrom` trong `delivery.repository.ts` (6bb9b34a) đúng quy ước `{target}From{source}` của rules [ĐX].
- **Plan mode của Cursor**: `~/.cursor/plans/pick_up_material_sequence_fed3b313.plan.md` (21/05/2026) – "Thêm cột Material Sequence vào Excel PICK UP LIST… căn chỉnh với WMS cũ", có 5 todo (SQL export, service, cột Excel, proto `mtrl_seq`, verify), tất cả `completed`. Khớp các commit `582ce741` (add mtrl_seq), `818fc113`/`a58d31b3`/`72dacc3d` (`delivery-work-order-template.ts`) [ĐX].
- **Trace hệ thống legacy bằng AI**: `chat-trace-outbound-api.md` (26/05) phân tích luồng `saveDelivery` legacy → MRP → MES để làm đúng logic khi port. Tài liệu này có đoạn AI tự đính chính kết luận sai trước đó, tức là bạn đã chất vấn câu trả lời của AI.
- Bộ spec `proposal.md / design.md / tasks.md` (port 29 trang Webix → Next.js): **phần code tương ứng do Dai Ho commit** (`material-registration` 2026-04-22 → 05-02). Có thể bạn nhận bộ spec này từ team/AI chứ không phải tác giả [GĐ]. Không tính đây là đóng góp của bạn khi chưa xác nhận.

### 3.3 Khác
- `~/.cursor/skills`: 1.365 skill được cài hàng loạt ngày 08/04/2026 (bộ skill cộng đồng). Không có bằng chứng dùng cụ thể → **không tính** là năng lực.
- Claude Code: thư mục session của SAAS_Internal chỉ có phiên hiện tại (12/2026). Claude Code mặc định xóa transcript sau khoảng 30 ngày nên **không kết luận được** việc dùng hay không dùng trong giai đoạn 11/2025–05/2026.
- GitHub Copilot (`~/.copilot`) bắt đầu từ 29/07/2026, **sau** giai đoạn dự án → không tính.

## 4. Đánh giá

**Điểm tích cực**
1. **Áp dụng AI sớm và có hệ thống**: chuyển từ "chat/plan" (Antigravity) sang "agent sinh code trong IDE" (Cursor) trong khoảng 3 tháng.
2. **Có kiểm soát**: rules chống over-engineering/"ANTI-AI naming", plan mode có todo và verify, lặp nhiều vòng với plan, tự đề xuất phương án (Option A).
3. **Dùng AI để đọc hệ thống legacy** (trace luồng, RCA đa DB): giúp làm nhanh trên codebase lớn và lạ.
4. **Năng suất cao, đi xuyên tầng**: ví dụ "get material with CO selected" xong proto → service → BFF → FE trong khoảng 1 giờ (11:39 → 12:48, 07/05/2026) [ĐX theo giờ commit].

**Rủi ro / điểm cần cải thiện** (liên quan trực tiếp đến AI)
1. **Tỉ lệ code do agent sinh rất cao (~95%) nhưng không có test nào**: không có lưới an toàn cho code sinh tự động. Ví dụ rủi ro trong `deductLocationInventory` (xem CONTRIBUTION_ANALYSIS §3.5) là loại lỗi logic mà agent hay tạo và test sẽ bắt được.
2. **Commit lặp và message lệch nội dung** (ví dụ "rename column" ×7 hash) trùng thời điểm dùng agent. Đây là dấu hiệu commit theo phiên agent thay vì theo đơn vị thay đổi.
3. **Lỏng kiểu ở ranh giới** (`any`, nhận cả mảng lẫn chuỗi) là kiểu "vá cho chạy" mà agent hay đề xuất.
4. **Không ghi nhận AI trong git/MR**: tốt cho riêng tư, nhưng team không biết phần nào cần review kỹ hơn. Có thể cân nhắc quy ước nội bộ.

**Khuyến nghị**
- Thêm vào rules: "mọi thay đổi ở service phải kèm unit test" và yêu cầu agent sinh test trước (TDD), nhất là logic tồn kho/xuất kho.
- Gộp các commit từ phiên agent (squash) trước khi push. Viết message theo nội dung thật.
- Lưu lại plan/trace quan trọng vào repo (`docs/`) thay vì chỉ ở `~/.cursor`/`~/.gemini`, để tri thức không mất.

## 5. Câu hỏi cần xác nhận
1. Bạn có phải tác giả của `.cursor/rules/*.mdc` và bộ `proposal/design/tasks.md` không, hay nhận từ team?
2. Ngoài Antigravity/Cursor, trong 11/2025–05/2026 bạn có dùng Claude Code, ChatGPT, Copilot… không? (máy không còn dấu vết)
3. Team/công ty có chính sách hay khuyến khích dùng AI không? Thông tin này giúp chọn cách diễn đạt trong CV.
