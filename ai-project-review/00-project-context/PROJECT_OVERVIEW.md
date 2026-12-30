# PROJECT_OVERVIEW — Nền tảng SaaS Factory (workspace `SAAS_Internal`)

> Giai đoạn 00 — Thu thập ngữ cảnh dự án. Tài liệu này **không chứa nội dung CV** và **không đánh giá đóng góp cá nhân**.
> Ngày audit: 2026-11-28. Chỉ đọc source (không sửa, không chạy ứng dụng, không có `node_modules`, không có DB).

## 0. Quy ước và phạm vi

**Nhãn bằng chứng**
- **[ĐX]** — Đã xác minh: có đường dẫn file/dòng hoặc kết quả lệnh `git`/`grep`/đếm file.
- **[GĐ]** — Giả định/suy luận từ code, chưa xác nhận bằng runtime hay người trong dự án.

**Mức xác minh.** Việc đọc code do 6 agent chạy song song (nền tảng dùng chung, MRP, WMS, MES, LGS/SEOYOUNG, DevOps/legacy). Các con số sau do **tôi đối chiếu lại độc lập** bằng lệnh trực tiếp: số `@Query/@Mutation` của `saas-bff` (MES 119 / Logistics 68 / COM 14 / Auth 2), `saas-mrp-bff` (MRP 287), `saas-wms-bff` (WMS 188); số file test của từng repo; số entity; số file `.proto` (254); root commit trùng giữa `SEOYOUNG/*` và repo MES; các commit rewrite "New MRP"/"New WMS" (2026-04-22); việc `.gitlab-ci-production.yml` bị comment; tên các step saga trong `saas-wms-bff/.../delivery.resolver.ts`. Các nhận định còn lại là kết quả đọc code của agent, đã ghi [ĐX]/[GĐ] theo bằng chứng agent cung cấp.

**Phạm vi.** Toàn bộ `d:\HoangHao\CLV\SAAS_Internal` **trừ** `infoplus_accounting`, `clt-com`, `Accounting` (theo yêu cầu). Theo xác nhận của chủ dự án, tên "CLT_Office" không phải trọng tâm; phạm vi phân tích là nền tảng SaaS Factory nêu trong tài liệu này.

| Nhóm | Thư mục | Vai trò khi audit |
|---|---|---|
| Hiện hành | `saas-mrp-fe`, `saas-mrp-bff`, `saas-mrp-service` | MRP stack mới |
| Hiện hành | `saas-wms-fe`, `saas-wms-bff`, `saas-wms-service` | WMS stack mới |
| Hiện hành | `saas-mes-fe`, `saas-bff`, `saas-mes-domain` | MES stack; `saas-bff` là gateway chung MES+LGS+COM |
| Hiện hành | `saas-lgs-fe`, `saas-lgs-service` | LGS (logistics xuất/nhập khẩu); không có BFF riêng |
| Hiện hành | `COM/factory-com-{frontend,bff,backend-service,protobuf}` | Identity, tenant, menu/role/button authority |
| Hiện hành | `saas-portal` | Đăng nhập + launcher (SSO cookie dùng chung) |
| Hiện hành | `saas-protobuf`, `saas-common-ui` | Thư viện dùng chung (contract gRPC, UI) |
| Sản phẩm khách hàng | `SEOYOUNG/*` (5 repo) | Fork từ stack MES, phát triển module master-data riêng |
| Legacy (tham chiếu) | `WMS/mrp`, `WMS/wms` | Monolith Java Spring Boot + Webix/CRA (nguồn gốc) |
| Bản clone cũ | `MRP-old/*`, `WMS-old/*` | Clone trước migration 2026-04-22 |
| Bản nháp | `draft/*` | Phân kỳ, một repo đang conflict merge; không tin cậy |
| Tài liệu | `my_doc/`, `.cursor/rules/`, `chat-trace-outbound-api.md` | Ghi chú nội bộ; một phần đã lỗi thời (xem 7) |
| Script cục bộ | `ecosystem.config.js`, `start-all-services.ps1`, `.vscode` | Chỉ phục vụ Accounting/clt-com (ngoài phạm vi) |
| Dư thừa | `portal-frontend` | Portal bản cũ, song song với `saas-portal` |

## 1. Mục đích nghiệp vụ

**Dự án là gì.** Bộ ứng dụng SaaS đa tenant cho nhà máy sản xuất của CyberLogitec (CLV), gồm các phân hệ **MRP** (hoạch định vật tư), **WMS** (kho vật tư), **MES** (điều hành sản xuất), **LGS** (logistics xuất/nhập khẩu), **COM** (định danh/tenant/phân quyền) và **Portal** (đăng nhập, chọn hệ thống). Một nhánh khách hàng riêng, **SEOYOUNG**, được tách ra từ stack MES để dựng ERP master-data.
- [ĐX] Remote GitLab: `http://gitlab.cyberlogitec.com.vn/clv-factory/{saas|com}/...`; npm scope `@clv-factory-saas`, `@clv-factory-com`, `@clt-saas-ui`, `@clv-saas-sy`.
- [GĐ] Ngành khách hàng là may mặc: code có "fabric management", quản lý màu/spec vải, SKU, chuyền (line), seat, PDA. Tenant xuất hiện trong code: `SAMBU`, `SAMBULONGAN`, `XOILAC` (tenant demo), `SY`, và `CLV`/`CLT` (tenant vận hành, được bypass phân quyền).

**Bài toán giải quyết** [ĐX theo luồng code]:
1. **Chuỗi vật tư đến thành phẩm:** Customer Order (CO) → BOM sản phẩm → tính tiêu hao (CO Calculation) → lập/duyệt PO → nhận hàng (receiving/putaway) → tồn kho và "dedicate" vật tư cho CO → yêu cầu giao/phiếu xuất (delivery request/work order) → xuất kho (outbound).
2. **Đồng bộ giữa các phân hệ:** WMS ↔ MRP (kiểm tra và cập nhật số lượng xuất), WMS → MES (vật tư xuất sang xưởng), MRP → LGS (đẩy CO/PO), MRP → MES (đồng bộ CO).
3. **Điều hành xưởng (MES):** lập kế hoạch CO theo chuyền (smart plan forward/backward có tính ngày nghỉ), nhập kết quả từ PDA, dashboard thời gian thực qua Redis + socket.io.
4. **Logistics (LGS):** booking xuất/nhập, khai báo hải quan, shipment plan, BOM consume/update, payment.
5. **Nền tảng:** SSO qua cookie dùng chung, tenant tách theo database, menu/role/button authority tập trung ở COM.
6. **Thay thế monolith Java cũ** (Spring Boot 2.4/2.5 + MyBatis + Webix/CRA, 1 DB phân tách bằng cột `co_cd`) bằng microservice NestJS + Next.js, mỗi tenant một DB.

**Người dùng chính** [ĐX từ route/menu/code, vai trò cụ thể là GĐ]: nhân viên kế hoạch/mua hàng (MRP); thủ kho, văn phòng kho, operator PDA/handheld (WMS); planner, line manager/PIC, vận hành sàn (MES); nhân viên logistics xuất nhập khẩu (LGS); admin tenant và admin nền tảng CLV/CLT (COM).

## 2. Hiện trạng theo phân hệ (tóm tắt)

| Phân hệ | Hiện trạng [ĐX trừ ghi chú] |
|---|---|
| MRP | Stack mới có 71 `page.tsx` (70 trang + 1 dashboard placeholder). 202 operation GraphQL của FE đều có root field trong BFF. Service implement 303/342 rpc proto MRP (phần thiếu chủ yếu là ADM, đã chuyển sang COM). Còn khoảng trống: `ExportExcelBOM`, `ExportTemplateImportCo` có ở FE/BFF nhưng service không implement; 5 trang còn `TODO(backend)`; 19 route legacy Webix chưa port. |
| WMS | FE CRA/React 18, BFF Nest GraphQL (188 op WMS), service gRPC (168 `@GrpcMethod`). 26 op ADM ở BFF không có service tương ứng; FE đã comment 11 route nhưng code còn. Không có app PDA trong workspace. |
| MES | FE Next 16, `saas-bff` (119 op MES), `saas-mes-domain` (~30 module). Có 4 luồng đã trace đủ 3 tầng. Cron lưu lịch sử line-map nhiều khả năng không chạy [GĐ, suy từ code]. `holiday-config` FE đang chạy mock. |
| LGS | Phần Export lớn hơn Import. Có vài trang stub. Handler saga MRP→LGS nằm ở LGS, orchestrator ở `saas-mrp-bff`. |
| COM | Là identity + tenant + menu/role provider của toàn nền tảng; cấp JWT RS256 sống 300 ngày; tenant được tạo bằng `CREATE DATABASE ... TEMPLATE`. |
| Portal | `saas-portal` hiện hành; `portal-frontend` là bản cũ (Next 13.5.4, middleware bị comment). |
| SEOYOUNG | Fork giữ nguyên lịch sử. 77/95 page FE là placeholder; code thật ở Business Partner, Warehouse + Location tree, Specification, Item, Unit. |

## 3. Dòng thời gian (git) [ĐX]

| Mốc | Sự kiện |
|---|---|
| 2021-04-26 | Commit đầu của MRP legacy (`7d29e744`, "Init project"). `saas-mrp-service` và `saas-mrp-fe` thừa kế cùng root commit này. |
| 2022-07-20 | Commit đầu của WMS legacy. |
| 2024-01-26 → 2024-01-29 | Khởi tạo `saas-mes-fe`, `saas-bff`, `saas-mes-domain`, `saas-protobuf`. |
| 2024-09 | Khởi tạo các repo COM. |
| 2025-06-13 | Commit cuối của `WMS/wms` legacy (ngừng phát triển). |
| 2025-11 | `WMS/mrp` legacy còn nhánh `production-sambu` cập nhật 2025-11-14 (vẫn phục vụ khách [GĐ]). |
| 2025-12-24 | MES: "Using schema for each request (Multi tenant)". |
| 2026-02-23 | MES: "Tenant per Database". |
| 2026-03-01 | Tách MRP thành FE → BFF → BE ("SaaS-0: Separate MRP to FE --> BFF --> BE"). |
| 2026-04-22 | Commit rewrite "New MRP" (+95.859/−111.742 dòng) và "New WMS" (`b0e5f53f`, 928 file, +14.151/−60.988): thay Java/Spring Boot bằng NestJS trong một commit. |
| 2026-05-02 | Rewrite BFF/FE: "New MRP FE/BFF", "New WMS BFF". |
| 2026-05 | Nhánh `feature/SAAS-sync-data-WMS-to-MES`: đồng bộ WMS → MRP → MES (saga). |
| 2026-05-27 | Commit mới nhất ở các repo MRP; COM có commit đến 2026-06-30. |

Lưu ý: lịch sử git của `saas-mrp-service`, `saas-mrp-fe`, `saas-wms-service` **bao gồm toàn bộ lịch sử Java legacy**, nên số commit lớn (2.467 / 2.551 / 3.479) không phản ánh khối lượng code NestJS/Next.js. Code stack mới thật sự bắt đầu từ 2026-03/04.

## 4. Quy mô (số liệu đã đếm)

| Hạng mục | Số liệu |
|---|---|
| Repo trong phạm vi (đếm thư mục có `.git`) | 14 repo `saas-*` hiện hành + 4 repo COM + 1 `portal-frontend` (bản cũ) + 5 SEOYOUNG; ngoài ra các bản clone cũ/legacy/nháp (`MRP-old`, `WMS-old`, `draft`, `WMS`) |
| File `.proto` trong `saas-protobuf` | 254 (agent đếm: 197 service, 754 rpc) |
| FE page (`page.tsx`) | MRP 71, MES 32, LGS 21, SEOYOUNG 95 (77 placeholder) |
| Operation GraphQL ở BFF | MRP 287, WMS 188, `saas-bff` 203 (MES 119, LGS 68, COM 14, Auth 2), COM-BFF 63 |
| Entity | MRP 44, WMS ~25 entity (27 file), MES ~25 entity (28 file), LGS 14 |
| File test | MRP-FE 0, MRP-BFF 39 (toàn MES/LGS, 0 test MRP), MRP-service 0, WMS-FE 0, WMS-BFF 1, WMS-service 0, MES-FE 2, `saas-bff` 40, MES-domain 32, LGS-FE 0, LGS-service 1 |

## 5. Điểm đáng chú ý cho người tiếp quản

1. **Multi-tenant database-per-tenant** (`saas_<coCd>` + schema `<coCd>`), chọn từ claim `usrCoCd` của JWT; không có migration trong repo cho DB tenant. DDL/provisioning nằm ngoài repo (xem Q4).
2. **Không có pipeline production** trong repo: các include production/test bị comment; chỉ có `dev`, `uat`, `sy-uat`. Legacy Java vẫn có nhiều pipeline (gồm `production-sambu`).
3. **RBAC server-side yếu**: `MESPermissionGuard` fail-open (`if (!rule) return true`); 0/287 op MRP và 0 op WMS nằm trong permission map; Logistics/COM/Auth không có rule.
4. **Orchestration nằm ở BFF** (saga, đồng bộ MES/LGS/WMS), trái với rule trong `.cursor/rules/saas-monorepo-boundaries.mdc`. Saga recovery mới chỉ ghi log hoặc `markFailed`.
5. **Không có test thật** cho MRP/WMS; CI chỉ build + deploy Docker, không lint/test/scan; FE MRP bật `typescript.ignoreBuildErrors: true`.
6. **Rủi ro bảo mật cần xử lý** (không chép giá trị): `.npmrc` chứa token literal và được track trong git ở COM backend và COM BFF; JWT sống 300 ngày, không revoke, rpc `Logout` chưa implement; token nằm trong cookie không httpOnly/secure; `saas-portal` lưu mật khẩu plaintext vào `localStorage` khi bật "remember me"; WebSocket MES tin `userId/coCd` do client gửi; FE in token ra console.
7. **Lệch phiên bản** giữa các consumer: `saas-protobuf` 0.1.67 / 0.1.77 / 0.1.78; `factory-com-protobuf` 0.8.64 / 0.8.72 / 0.8.73; `saas-common-ui` 0.1.6 → 0.1.38. Nhiều clone local lệch origin (`saas-common-ui` chậm 78 commit, `factory-com-protobuf` chậm 23).

## 6. Hạn chế của lần audit này

- Không chạy được build/test/ứng dụng (không có `node_modules`, DB, secret). Mọi nhận định về hành vi runtime là suy luận từ code.
- Không đọc nội dung `env/.env.*` và giá trị token/secret (bị chặn hoặc cố ý không mở). Chỉ ghi tên file và loại rủi ro.
- Một số clone local cũ hơn origin; nội dung các package đã publish (`factory-com-protobuf` 0.8.67–0.8.73, `saas-common-ui` 0.1.14–0.1.38, `saas-protobuf` 0.1.78) không tái hiện được từ working tree.
- Không đối chiếu từng dòng 79 câu raw SQL của LGS và các file FE rất lớn; chưa đánh giá SQL injection toàn diện.
- Tài liệu nội bộ có phần lỗi thời (xem 7), nên chỉ dùng đối chiếu, không coi là sự thật.

## 7. Tài liệu nội bộ và độ tin cậy

| Tài liệu | Nhận định |
|---|---|
| `.cursor/rules/saas-monorepo-boundaries.mdc`, `saas-agent-discipline.mdc`, `saas-fe-styling.mdc` | Quy ước làm việc, còn hiệu lực. Chỉ lưu ý: quy ước "BFF không chứa domain logic" bị vi phạm bởi code saga hiện có. |
| `.cursor/rules/design.md`, `proposal.md`, `tasks.md` (2026-04-27) | Quy ước 3-file pattern đúng với code. **Trạng thái từng trang đã lỗi thời** (nói 6 trang xong/29 còn lại, trong khi nay có 71 page và hầu hết có op thật). |
| `chat-trace-outbound-api.md` (2026-05-26) | Đúng cho **Java legacy**, **không còn đúng** cho stack mới: luồng outbound nay là saga trong BFF qua gRPC, thứ tự ghi đã đảo (WMS commit trước, rồi MRP validate, rồi MRP update). Xem `ARCHITECTURE_ANALYSIS.md` mục 7.1. |
| `my_doc/code_review_mrp_service.md` | Mô tả bản Java đã bị thay ngày 2026-04-22; không áp dụng cho HEAD. |
| `my_doc/mrp-bff_code_review_report.md` | Nhắc Redis/WebSocket trong BFF MRP nhưng code không dùng (chỉ có dependency). |
| `my_doc/SEOYOUNG/wiki-specification-*.md` | Đúng về luồng, nhưng số dòng đã lệch sau các commit 2026-04-20..22. |
| `my_doc/ddl_xoilac_mrp.txt` | DDL một phần (12 bảng, schema `xoilac`), không đủ 44 bảng. |

## 8. Câu hỏi cần làm rõ

**Về phạm vi và vai trò**
- **Q1.** *(Đã đóng: "CLT_Office" không phải trọng tâm, phạm vi giữ nguyên.)*
- **Q2.** Trong git, đâu là tên tác giả/email của bạn (ví dụ có `Hao Nguyen`, `Hoang Hao Nguyen` xuất hiện ở `saas-wms-fe`, `saas-mes-fe`, `saas-mrp-fe`, `saas-sy-service`)? Cần để bước sau phân tích đóng góp đúng người. Tôi **không** tự suy đoán.

**Về hạ tầng và dữ liệu**
- **Q3.** Production chạy ở đâu và triển khai thế nào? Stack mới đã chạy production cho tenant nào chưa? Legacy `production-sambu` còn là bản chính cho khách không?
- **Q4.** DDL đầy đủ của DB tenant (`saas_<coCd>`: index, FK, unique) do ai/công cụ nào tạo? Tenant cũ nhận thay đổi schema mới bằng cách nào? (`DB_TEMPLATE` là template ngoài repo.)
- **Q5.** App PDA/mobile (gọi `wmsMobile*`, `createPDAHist`, `createPackingConfirm`, `mobileLogin`) nằm ở repo nào?
- **Q6.** Nơi lưu file upload của MRP/WMS ở dev/uat (không mount volume trong `docker run`)? Có giám sát/log tập trung nào ngoài repo không?

**Về nghiệp vụ và tích hợp**
- **Q7.** MRP `UpdateAccOutBound` bản mới đã bỏ ghi `mrp_invt_ded_his`/`mrp_invt_his`, nhánh move-available/ADV_QTY và gọi MES, so với legacy: đây là thiếu sót hay thay đổi chủ đích? Ai chịu trách nhiệm đẩy MES sau outbound (hiện BFF làm, fire-and-log)?
- **Q8.** Saga customer-order MRP→MES có handler ở đâu (domain MES không có controller)? `RevertAccOutBound` bên MRP đã triển khai chưa?
- **Q9.** Menu trong COM trỏ tới URL nào: `/contract/STK-REC-01` hay `/stock/STK_REC_01` (rewrite stale)? Trang legacy `stock/*` của MRP-FE còn sống không?
- **Q10.** `ExportExcelBOM` và `ExportTemplateImportCo` có kế hoạch implement không?
- **Q11.** SEOYOUNG là khách hàng nào, ngành gì, triển khai dedicated hay dùng chung hạ tầng? Hai repo `saas-sy-bff`, `saas-sy-service` đang ở nhánh `feature/SY-spec-config-information`: đã merge vào develop chưa?

**Về bảo mật**
- **Q12.** Token trong `.npmrc` (COM backend, COM BFF, COM frontend; và có thể `saas-protobuf`, `saas-common-ui`) có còn hiệu lực/đã rotate chưa? Trong quá trình audit, một lệnh của agent DevOps đã vô tình in ra giá trị token của `.npmrc` ở `saas-protobuf` hoặc `saas-common-ui` trong output công cụ (bị hệ thống chặn, không ghi vào báo cáo). Nếu token còn hiệu lực, nên cân nhắc rotate.
- **Q13.** Các file `env/.env.*` được track trong git (nhiều repo) có chứa secret thật (JWT key, DB password) không? Chỉ biết chúng được track; chưa đọc nội dung.
- **Q14.** Truy cập gRPC bằng `x-service-token` không kèm JWT hiện bị từ chối ở interceptor (`Invalid tenant id`). Có luồng nào (cron, saga recovery) đang dựa vào đường này không?
