# PROJECT_OVERVIEW — CLT Office (phân hệ Kế toán / Accounting)

> Giai đoạn 00 (Project context). Tài liệu này mô tả **dự án**, chưa đánh giá đóng góp cá nhân và chưa có nội dung CV.
> Ngày khảo sát: 2026-11-28. Phạm vi: toàn bộ workspace `d:\HoangHao\CLV\CLT_Office`.
>
> Quy ước nhãn độ tin cậy:
> - **[Đã xác minh]** — đã mở file / chạy lệnh đếm trên source, có đường dẫn chứng cứ.
> - **[Giả định]** — suy luận từ tên file, comment hoặc tài liệu; chưa có bằng chứng trực tiếp trong code.
> - **[Chưa rõ]** — không có thông tin trong workspace.

---

## 1. Mục đích nghiệp vụ

**Dự án là gì.** CLT Office là một nền tảng SaaS đa tenant (mỗi công ty là một tenant). Trọng tâm của workspace này là **phân hệ Kế toán (ACC)**: di trú ứng dụng kế toán desktop cũ **InfoERP Gold** (WinForms, SQL Server) sang kiến trúc web hiện đại (React + NestJS + PostgreSQL), giữ nguyên nghiệp vụ và tên bảng `AC_*_T` của hệ thống cũ để đảm bảo "parity".

Bằng chứng:
- [Đã xác minh] Hệ legacy: `infoplus_accounting/CLAUDE.md` mô tả ".NET Framework 4.8 WinForms", logic nằm trong SQL Server stored procedure, hơn 400 project màn hình. Chỉ tên file `INFOMIS_WINUI_SOLUTION.sln` có chữ "WINUI", còn công nghệ thật là WinForms.
- [Đã xác minh] Định nghĩa quy trình migrate: `infoplus_accounting/analyze.md` (sub-agent `screen-analyzer`: đọc file `.cs` legacy + ảnh chụp màn hình, xuất tài liệu phân tích và kế hoạch di trú).
- [Đã xác minh] Hệ mới: 4 repo `clt-accounting/{acc-proto,acc-service,acc-bff,acc-fe}`, comment trong proto ghi rõ bảng và màn legacy, ví dụ `// AC_SALE_ORDER_H_T — legacy ACSA10110000` (`clt-accounting/acc-proto/CLAUDE.md`).

**Vấn đề được giải quyết.**
- Thay thế phần mềm kế toán desktop bằng ứng dụng web nhiều công ty, không cài đặt phía client. [Giả định về động cơ kinh doanh; phần kiến trúc đã xác minh.]
- Tạo tenant tự động: khi có sự kiện tạo công ty, acc-service tự tạo schema PostgreSQL riêng và seed dữ liệu mặc định (`clt-accounting/acc-service/src/infrastructure/kafka/acc-tenant-provision.service.ts`).
- Đưa nghiệp vụ kế toán Việt Nam lên web: chứng từ thu/chi tiền mặt và tiền gửi, mua hàng, bán hàng, hóa đơn, tài sản cố định, công cụ dụng cụ, giá thành công trình, sổ sách, báo cáo tài chính, kê khai thuế.
- Dùng chung hạ tầng với các phân hệ khác (COM, thông báo, file, HRM, Sale) thông qua một shell frontend (host-fe) và các dịch vụ dùng chung.

**Người dùng chính.**
- Kế toán viên và kế toán trưởng của công ty tenant. [Giả định, suy ra từ nghiệp vụ.]
- Quản trị tenant / nhà vận hành nền tảng (màn quản lý tenant, user, role, menu nằm ở COM: `clt-com/com-fe/README.md`). [Đã xác minh về sự tồn tại của các màn; mức độ phân quyền chi tiết chưa kiểm tra.]
- Có các màn báo cáo `*-kr` (ví dụ `general-journal-kr`, `daily-fund-report-kr`, `account-ledger-kr`) và bản dịch `ko` trong `acc-service/src/translation/` → có người dùng/khách hàng Hàn Quốc. [Giả định.]

**Miền nghiệp vụ** (chi tiết ở `MODULE_CATALOG.md`): danh mục dùng chung · số dư đầu kỳ · tiền mặt · tiền gửi và tiền gửi có kỳ hạn · mua hàng/hóa đơn đầu vào · bán hàng/hóa đơn đầu ra · tài sản cố định · công cụ dụng cụ (CCDC) · chi phí trả trước · xây dựng/giá thành · tổng hợp, kết chuyển, đánh giá lại ngoại tệ, khóa sổ · sổ sách và báo cáo · thuế.

---

## 2. Bức tranh hệ thống (một dòng)

```
Browser → host-fe (shell, Module Federation) ─┬→ acc-fe  → acc-bff (REST) → acc-service (gRPC) → PostgreSQL (schema acc_<coCd>)
                                              ├→ com-fe  → com-bff (REST) → com-service (gRPC) → PostgreSQL (public / saas_<coCd>)
                                              └→ sale/hrm/... (remote khác)
com-service ──Kafka outbox──▶ ntfc-service (thông báo)        acc-service ◀──Kafka (tenant provisioning)
```
Chi tiết ở `ARCHITECTURE_ANALYSIS.md`.

---

## 3. Cấu trúc workspace

[Đã xác minh] bằng `ls` và `git` trong từng thư mục. `CLT_Office/` bản thân **không phải** git repo; mỗi thư mục dưới đây là một repo độc lập.

| Thư mục | Vai trò | Repo git |
|---|---|---|
| `clt-accounting/acc-proto` | Contract gRPC của ACC (241 file `.proto`, 125 service, 689 RPC) | Có |
| `clt-accounting/acc-service` | Microservice gRPC chứa toàn bộ nghiệp vụ kế toán | Có |
| `clt-accounting/acc-bff` | REST BFF, gọi acc-service qua gRPC | Có |
| `clt-accounting/acc-fe` | Frontend kế toán (React), chạy độc lập hoặc làm remote Module Federation | Có |
| `clt-com/com-proto`, `com-service`, `com-bff`, `com-fe` | Nền tảng dùng chung: đăng nhập/JWT, user, role, menu, company/tenant, mã chung, thông báo (proxy), audit log | Có (4 repo) |
| `clt-ntfc/ntfc-proto`, `ntfc-service` | Dịch vụ thông báo (email, web push, in-app) | Có (2 repo) |
| `clt-common/clt-common-fe` | Thư viện UI dùng chung `@clt-office/common-fe` (design system, Storybook) | Có |
| `clt-common/host-fe` | Shell Module Federation nạp các remote | Có |
| `clt-deployment` | docker-compose, cấu hình dùng chung, nginx, CI template cho dev/test/uat/prod | Có |
| `acc-spec-kit` | Đặc tả (spec) theo sprint 1–8, 159 file `spec.md` | Có |
| `infoplus_accounting` | Hệ thống legacy làm nguồn tham chiếu (read-only), kèm tài liệu phân tích `my-documents/` | Có |
| `docs/`, `notes/`, `my_documents/`, `.superpowers/` | Ghi chú, kế hoạch triển khai, ledger SDD (không phải code) | Không |
| `tools/` | "CLT Microservices Dashboard" (Electron/Node) để chạy nhiều service local | Không |
| `ecosystem.config.js` | pm2: chạy 5 tiến trình dev (acc-service, acc-bff, acc-fe, com-service, com-bff) | — |
| `scripts/Set-GitUsers.ps1` | Đặt `user.name/email` cục bộ cho mọi repo | — |

**Quy mô mã và lịch sử** (đếm trực tiếp, bỏ `node_modules`, `dist`):

| Repo | Commit | Nhánh hiện tại | File test |
|---|---|---|---|
| acc-proto | 817 | `develop` | 0 (kiểm bằng `buf lint` + `buf breaking` trong CI) |
| acc-service | 1.336 | `fix/bug` | 334 (`*.spec.ts`, 1 e2e) |
| acc-bff | 764 | `fix/bug` | 33 spec |
| acc-fe | 3.150 | `fix/bug` | 319 (`*.test.ts[x]`) |
| com-service | 726 | `develop` | 71 spec |
| com-bff | 346 | `ntfc-test` | 16 spec |
| com-fe | 151 | `develop` | 29 |
| host-fe | 168 | `develop` | 0 |
| clt-common-fe | 237 | `develop` | 53 |
| ntfc-service | 182 | `develop` | 31 |

- Lịch sử 4 repo ACC bắt đầu từ **2026-07-08** và mới nhất đến **2026-11-27** (`git log --format=%ad`).
- Mỗi repo ACC có nhiều tác giả (ít nhất 8 người, kể cả tài khoản CI `saas-ci` ở acc-proto). Phần đóng góp từng người **thuộc giai đoạn 02**, chưa phân tích ở đây.

---

## 4. Quy trình phát triển (đã quan sát)

1. **Đặc tả → phân tích → kế hoạch → code.**
   - BA/PO viết spec theo `acc-spec-kit/SPEC-GUIDELINES.md` (Vietnamese, user story P1–P3, Given/When/Then, FR-xxx, validation rule).
   - Phân tích màn legacy bằng sub-agent `screen-analyzer`, xuất `*_Analysis_Migration_Plan.md` vào `infoplus_accounting/my-documents/` (195 file, trong đó 75 file `_Note.md`).
2. **Triển khai 4 repo theo thứ tự `acc-proto` → `acc-service` → `acc-bff` → `acc-fe`.** Mỗi thay đổi API cần `.changeset/*.md` (chỉ cho `patch`) để CI publish proto lên GitLab npm registry (`acc-proto/CLAUDE.md`).
3. **SDD ledger** (`.superpowers/sdd/<plan>/progress.md`): controller viết brief từng task → subagent implement → subagent review từ diff → người commit. Ví dụ kế hoạch 12 task trải 4 repo cho import Excel đối tượng chi phí (nhánh `DEV-055-cost-object-excel-import`). [Đã xác minh qua báo cáo khảo sát `.superpowers/`.]
4. **CI/CD GitLab**: `develop` → dev, `test` → test, `uat` → uat, `master` → prod ("future" theo README); image lên `harbor.cyberlogitec.com.vn/erp/<service>:<branch>` (`clt-deployment/README.md`).
5. **Quy tắc chất lượng**: husky `pre-commit` chạy eslint, `pre-push` chạy `tsc --noEmit` (acc-service); acc-fe có `.claude/rules` và `.claude/skills` hướng dẫn UI cho AI.

---

## 5. Những điểm cần lưu ý ngay (tóm tắt rủi ro/nợ kỹ thuật đã xác minh)

| # | Phát hiện | Bằng chứng |
|---|---|---|
| 1 | Lệch version proto: bff/service pin `@clv-factory-acc/acc-proto` **0.7.211**, repo `acc-proto` local ghi **0.7.205** | `acc-service/package.json`, `acc-bff/package.json`, `acc-proto/package.json` |
| 2 | Không có changeset thì release proto bỏ qua im lặng, `mr-check` không bắt lỗi này | `acc-proto/CLAUDE.md` |
| 3 | `acc-bff/config/dev.json` commit sẵn khóa `TAX_LOOKUP_API_TOKEN` (giá trị dạng plaintext trong repo; **không** in ở đây) | `acc-bff/config/dev.json` |
| 4 | `clt-deployment` chứa secret plaintext (README tự cảnh báo, yêu cầu repo Private) | `clt-deployment/README.md` |
| 5 | Danh sách ~125 package proto khai **thủ công** trong `acc-service/src/helpers/setup.ts`; thêm domain phải sửa tay | `acc-service/src/helpers/setup.ts` |
| 6 | README nhiều repo đã cũ: `acc-service/README.md` còn ghi `file:../acc-proto`, `acc-fe/README.md` không nhắc Module Federation, `acc-fe/PORTING.md` nhắc GraphQL/Apollo đã gỡ | các README tương ứng |
| 7 | `DB_NAME` không nhất quán: `DEPLOYMENT.md` mặc định `accounting`, `config/dev.json` và code dùng `INFOERP` | `acc-service/DEPLOYMENT.md`, `config/dev.json`, `tenant-datasource.manager.ts` |
| 8 | `AC_TERM_DEPOSIT_T` trên dev có **2 dạng** (chỉ `acc_sambu` có dạng cột mà code đang dùng), cần migration trước release | memory dự án (ghi 2026-11-11), chưa có trong migration của repo |
| 9 | Test FE chạy môi trường `node` (chỉ hàm thuần, không render component) | `acc-fe/vitest.config.ts` |
| 10 | `host-fe` không có test; `com-proto` có script `test` trỏ tới thư mục không tồn tại | `host-fe`, `com-proto/package.json` |

---

## 6. Thông tin còn thiếu / không xác minh được

- **Mức hoàn thành thực tế của từng màn hình.** Báo cáo chỉ đếm thư mục/RPC, chưa chạy ứng dụng, chưa đọc `Status` trong 159 `spec.md`. Không kết luận được màn nào "xong".
- **Pipeline CI/CD thật của acc-service, acc-bff, acc-fe** (chỉ thấy `Dockerfile.dev`). Cách deploy `com-fe` cũng chưa tìm thấy (không có CI file, không có service trong compose).
- **Môi trường production**: README ghi prod là "future" nhưng compose/nginx/garage cho prod đã tồn tại.
- **Code của `hrm-core`, `sale-*`, `file-service`, `file-bff`** không nằm trong workspace.
- **Hành vi runtime** (hiệu năng, độ phủ test thật): chưa chạy `jest`/`vitest`.
- **Ý nghĩa nghiệp vụ một số tên**: `circular-80` (chỉ có module + repository có TODO), mã `B10`, `B10T`, `S16` (xuất hiện trong ghi chú dự án nhưng không nằm trong repo legacy đã đọc).

---

## 7. Câu hỏi cần làm rõ (để giai đoạn 01–03 chính xác hơn)

1. **Phạm vi "dự án CLT_Office" của bạn** gồm những repo nào: chỉ 4 repo `clt-accounting` hay cả COM/NTFC/common/deployment? (Điều này quyết định phần đóng góp ở giai đoạn 02.)
2. **Vai trò chính thức** của bạn (Fullstack / Backend / Frontend / Tech lead?) và các module bạn là người chịu trách nhiệm chính (từ ghi chú dự án có thể thấy CCDC, tiền gửi có kỳ hạn, tài khoản ngầm định, import Excel đối tượng chi phí — cần bạn xác nhận).
3. **Trạng thái release**: hệ thống đã chạy production với khách hàng thật chưa, hay mới ở dev/uat? (Ảnh hưởng đến cách mô tả kết quả.)
4. **Số liệu quy mô thật** (số tenant, số người dùng, số chứng từ) có thể dùng được không? Trong repo không có.
5. **Quy ước mã `B10`, `B10T`, `S16`**: nguồn tài liệu nào định nghĩa (spec của BA, hay mã màn trong DB)? Cần để mô tả đúng nghiệp vụ tiền gửi/CCDC.
6. **Các nhánh `fix/bug`** hiện ở acc-service/acc-bff/acc-fe: đây là nhánh làm việc thường xuyên hay nhánh tạm? (Ảnh hưởng đến cách đọc lịch sử commit.)
7. **Công cụ AI** (Claude Code, superpowers, spec-kit, screen-analyzer) được team dùng chính thức hay chỉ cá nhân bạn? Nếu chính thức thì có thể ghi như một phần quy trình của dự án.
