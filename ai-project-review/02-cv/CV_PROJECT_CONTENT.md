# CV – Nội dung kinh nghiệm dự án SaaS Factory (CyberLogitec)

> Soạn 2026-12-19, dựa trên `../00-project-context/` và `../01-contribution/` (CONTRIBUTION_ANALYSIS, AI_USAGE_ANALYSIS).
> Mọi gạch đầu dòng đều có commit/file làm bằng chứng (xem bảng cuối). Chỗ `[...]` là thông tin bạn cần tự điền. Không có số liệu "tăng X% hiệu năng" vì repo không có dữ liệu đo.

---

## A. Bản tiếng Anh (dán vào CV)

### Software Engineer (Full-stack) – CyberLogitec Vietnam · Nov 2025 – May 2026 `[điền chức danh/thời gian chính thức]`
**Project: CLV SaaS Factory** – multi-tenant SaaS suite for manufacturing & logistics (MRP, WMS, MES, Logistics, Identity/Tenant management, SSO Portal) plus a customer-specific product line (SEOYOUNG). Team of ~25 engineers `[điền chính xác nếu biết]`.

**Tech:** TypeScript, React 18/19, Next.js, NestJS (GraphQL BFF – Apollo, gRPC microservices), Protocol Buffers, PostgreSQL (database-per-tenant), TypeORM, ExcelJS, Java Spring Boot + MyBatis, Webix, JWT (RS256) SSO, Git/GitLab.

- Rebuilt the **WMS outbound pick-up workflow** in NestJS to persist all steps (inventory deduction by location, bulk outbound lines, inventory-detail split, delivery-order status, history) in a **single database transaction**, replacing a sequence of independent queries.
- Delivered **Excel-based delivery import/export** for WMS: validation feedback via a downloadable error workbook (ExcelJS → base64 over GraphQL), and a Pick-up List export aligned column-by-column with the legacy system.
- Implemented features **end-to-end across 4 layers** (Protobuf contract → gRPC service SQL → GraphQL BFF → Next.js UI), e.g. material lookup filtered by selected customer orders, CO pickers restricted to MRP-approved orders, supplier-scoped material lists.
- Implemented **SSO from the Portal into WMS** (JWT verification in a Spring Security filter + token handling in the React client), and company-scoped filtering for the multi-tenant **User Management** module (backend, BFF, admin UI, portal).
- During the legacy-to-NestJS migration, delivered MRP features on the Java/MyBatis + Webix stack (material consumption, material ratio by CO, additional quantity, waiting-zone inventory, inventory synchronization) and resolved **cross-database query defects** by replacing direct joins to identity-service tables with gRPC lookups.
- Built **master-data screens for a customer product (SEOYOUNG)** in React/TypeScript: warehouse management with hierarchical location tree, specification configuration with typed options, duplicate-name validation and unsaved-changes guard.
- Worked in an **AI-assisted engineering workflow**: used Cursor (agent + plan mode) and Google Antigravity for root-cause analysis, legacy-flow tracing, implementation planning and code generation, governed by workspace rules (minimal diffs, layer boundaries, function-size and naming constraints), with all generated code reviewed and integrated by me.
- Contributed to **14 repositories** (~70 logical commits) across 6 modules.

> Ngắn gọn (3 dòng, cho CV 1 trang):
> - Built full-stack features (Next.js/React · NestJS GraphQL BFF · NestJS gRPC · Protobuf · PostgreSQL) across MRP, WMS and identity modules of a multi-tenant manufacturing SaaS.
> - Re-implemented WMS outbound pick-up as a single DB transaction; delivered Excel import/export with error reporting; implemented Portal→WMS SSO (JWT).
> - Applied AI-assisted development (Cursor agent, Google Antigravity) with explicit coding rules for planning, legacy analysis and implementation.

## B. Bản tiếng Việt

### Kỹ sư phần mềm (Full-stack) – CyberLogitec Việt Nam · 11/2025 – 05/2026
**Dự án: CLV SaaS Factory**: bộ SaaS đa tenant cho sản xuất & logistics (MRP, WMS, MES, Logistics, quản lý định danh/tenant, Portal SSO) và dòng sản phẩm riêng cho khách hàng SEOYOUNG.

**Công nghệ:** TypeScript, React 18/19, Next.js, NestJS (GraphQL BFF – Apollo, microservice gRPC), Protocol Buffers, PostgreSQL (mỗi tenant một database), TypeORM, ExcelJS, Java Spring Boot + MyBatis, Webix, SSO bằng JWT (RS256), Git/GitLab.

- Viết lại **luồng pick-up/xuất kho của WMS** trên NestJS để toàn bộ các bước (trừ tồn theo vị trí, ghi dòng xuất kho hàng loạt, tách chi tiết tồn, cập nhật trạng thái DO, ghi lịch sử) chạy trong **một transaction**, thay cho chuỗi truy vấn rời rạc.
- Xây dựng **import/export Excel cho Delivery** của WMS: trả về file Excel lỗi để người dùng tải về (ExcelJS → base64 qua GraphQL), và file Pick-up List khớp từng cột với hệ thống cũ.
- Phát triển tính năng **xuyên 4 tầng** (hợp đồng Protobuf → SQL ở service gRPC → GraphQL BFF → giao diện Next.js), ví dụ: tra cứu vật tư theo các đơn hàng (CO) đã chọn, chỉ cho chọn CO đã duyệt MRP, lọc vật tư theo nhà cung cấp.
- Làm **SSO từ Portal vào WMS** (xác thực JWT trong Spring Security filter và xử lý token phía React), và **lọc theo công ty** trong module Quản lý người dùng đa tenant (backend, BFF, giao diện admin, portal).
- Trong giai đoạn chuyển từ hệ thống cũ sang NestJS: làm các chức năng MRP trên Java/MyBatis + Webix (tiêu hao vật tư, tỉ lệ vật tư theo CO, số lượng bổ sung, tồn kho khu chờ, đồng bộ tồn kho) và sửa **lỗi truy vấn chéo database**: thay join trực tiếp sang bảng của service định danh bằng gọi gRPC.
- Xây dựng **màn hình master-data cho khách hàng SEOYOUNG** (React/TypeScript): quản lý kho với cây vị trí phân cấp, cấu hình thông số kỹ thuật có kiểu, kiểm tra trùng tên, cảnh báo khi rời trang chưa lưu.
- Làm việc theo **quy trình có AI hỗ trợ**: dùng Cursor (agent, plan mode) và Google Antigravity để phân tích nguyên nhân lỗi, trace luồng hệ thống cũ, lập kế hoạch và sinh code. Agent chạy theo bộ rules (diff tối thiểu, đúng phân tầng, giới hạn kích thước hàm và quy tắc đặt tên); tôi tự review và tích hợp toàn bộ code do AI sinh ra.
- Đóng góp trên **14 repository** (khoảng 70 commit logic), thuộc 6 module.

## C. Kỹ năng có bằng chứng từ dự án (cho mục Skills)

| Nhóm | Kỹ năng | Bằng chứng chính |
|---|---|---|
| Frontend | React, Next.js (App Router), TypeScript, Apollo Client/GraphQL, Webix, CRA | `saas-mrp-fe`, `saas-wms-fe`, `saas-sy-fe`, `factory-com-frontend` |
| Backend | NestJS (GraphQL code-first, gRPC), TypeORM QueryBuilder/raw SQL, transaction | `saas-wms-service/src/domains/stk/delivery/delivery.repository.ts`, `saas-wms-bff`, `saas-mrp-bff` |
| Contract | Protocol Buffers (versioned package, changeset) | `saas-protobuf` `b1cbb189`, `582ce741` |
| Database | PostgreSQL, SQL tham số hóa, subquery BOM/CO | `saas-mrp-service d03091c7` |
| Legacy | Java Spring Boot, MyBatis XML, Spring Security JWT | `saas-wms-service c032b61e`, MRP 03/2026 |
| File | ExcelJS (tạo template, merge cell, file lỗi) | `delivery-error-excel.ts`, `delivery-work-order-template.ts` |
| AI tooling | Cursor Agent/Plan/Rules, Google Antigravity | `AI_USAGE_ANALYSIS.md` |

## D. Những điều KHÔNG nên ghi (vì không có bằng chứng, hoặc sai)
- ❌ "Led / architected the migration to NestJS": hai bản rewrite 2026-04-22 do người khác thực hiện.
- ❌ "Designed the multi-tenant architecture / saga / Redis / socket.io": bạn không đụng vào các phần này.
- ❌ "Wrote unit/integration tests", "set up CI/CD": không có bằng chứng.
- ❌ Số liệu hiệu năng/doanh thu/% cải thiện: repo không có dữ liệu đo.
- ⚠️ "Production": repo không có pipeline production. Chỉ dùng chữ "production" nếu bạn chắc chắn tính năng đã chạy thật cho khách.
- ⚠️ Port trang Webix → Next.js theo bộ spec `proposal/design/tasks.md`: code tương ứng do người khác commit. Chỉ ghi nếu bạn thực sự tham gia.
- ⚠️ Tỉ lệ "~95% code do AI sinh" (từ Cursor tracking): **không đưa vào CV**. Giữ cho tự đánh giá và trả lời phỏng vấn nếu được hỏi.

## E. Gợi ý trả lời phỏng vấn (dựa trên việc thật)
1. **"Kể về một vấn đề khó"**: Lỗi truy vấn chéo database ở MRP (bảng `adm_cnt` thuộc DB COM, không tồn tại trong DB tenant MRP). Bạn phân tích nguyên nhân (có dùng AI), cân nhắc phương án gọi gRPC `getCountryList` và chọn "Option A" bỏ lookup. Commit `af150011`.
2. **"Đảm bảo tính nhất quán dữ liệu"**: Luồng pick-up WMS: gom 6 bước vào `manager.transaction`, tách helper thuần (`invGroupsFrom`, `mtrlTotalsFrom`). Điểm cải thiện tiếp theo nên nói chủ động: thêm test và chặn trường hợp thiếu tồn.
3. **"Bạn dùng AI thế nào?"**: Antigravity cho RCA/plan (03/2026) → Cursor agent + rules + plan mode (04–05/2026). Ví dụ plan "PICK UP Material Sequence" có 5 todo, verify với legacy. Bài học: cần test cho code do agent sinh, cần squash commit.

## F. Bảng truy vết bằng chứng
| Gạch đầu dòng | Commit / file |
|---|---|
| Pick-up transaction | `saas-wms-service 6bb9b34a` (`delivery.repository.ts`, `persistPickUpItems`) |
| Excel import/export | `saas-wms-bff 78dfb3ac` (`delivery-error-excel.ts`), `saas-wms-service a58d31b3`/`72dacc3d` (`delivery-work-order-template.ts`), `saas-wms-fe 0be29be4`, `saas-protobuf 582ce741` |
| Xuyên 4 tầng (CO) | `saas-protobuf b1cbb189` → `saas-mrp-service d03091c7` → `saas-mrp-bff 85af3b45` → `saas-mrp-fe 67c79465`; `a3a66df2`, `c1f6a8a6`, `5be122e3` |
| SSO Portal → WMS | `saas-wms-service c032b61e` (`JwtFilter.java`, `JwtProvider.java`, `TokenService.js`) |
| User Management theo công ty | `factory-com-backend-service f5b0c360`, `factory-com-bff 421ebd69`, `factory-com-frontend 63c611b3`, `portal-frontend 4ec2487e` |
| MRP legacy + cross-DB | `af150011`, `de3a0ef9`, `b4fbcc99`, `cf7d301a`, `7e5ae6ce`, `52ee6556`, `4800f0df`, `b443cb77`; FE `8a4dbdcf`, `63518e4a` |
| SEOYOUNG | `saas-sy-fe d283df97`, `01ed099d`, `5e263edd`, `baeb33fb`, `6c788924`; `saas-sy-service 798ed955` |
| AI workflow | `~/.cursor/ai-tracking/ai-code-tracking.db`, `~/.cursor/plans/pick_up_material_sequence_*.plan.md`, `~/.gemini/antigravity/brain/*`, `SAAS_Internal/.cursor/rules/*`, `chat-trace-outbound-api.md` |
| 14 repo / ~70 commit | `../01-contribution/CONTRIBUTION_ANALYSIS.md` §1–2 |
| Team ~25 người | 28 email local-part khác nhau commit trong 11/2025–05/2026 ở các repo trong phạm vi (gồm `gitlab[bot]` và có thể trùng người) [GĐ] |
