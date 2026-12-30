# COM architecture — ghi chú tìm hiểu

Thư mục gom các ghi chú về module COM (`clt-com`) và vai trò của nó trong CLT Office.

## Nội dung

| File | Là gì |
|---|---|
| [com-overview.html](com-overview.html) | Trang tổng quan có sơ đồ: kiến trúc, dữ liệu tenant, luồng đăng nhập, phân quyền, tạo tenant, rủi ro. Mở bằng trình duyệt. Bản online: https://claude.ai/artifact/6m5bnaye44ECfz7GezZiX5 |
| [com-spec-vs-code.md](com-spec-vs-code.md) | Đối chiếu spec `acc-spec-kit` (Sprint 1 & 2) với code hiện tại, kèm `file:line` |
| [tenant-provisioning.md](tenant-provisioning.md) | Luồng tạo tenant chi tiết (BFF → gRPC → transaction → outbox → ACC/NTFC) + trade-off schema-per-tenant vs database-per-tenant |
| [tenant-provisioning-slides.html](tenant-provisioning-slides.html) | 20 slide có animation trình bày nội dung trên. Mở bằng trình duyệt; ← → / Space để chuyển, F toàn màn hình |
| [tenant-schema-lifecycle.md](tenant-schema-lifecycle.md) | Vòng đời schema của tenant: tạo (COM `saas_<co>` + ACC `acc_<co>`), thêm user/role, sửa hoặc thêm bảng (migration lặp schema + template), UAT/PROD (container tự migrate), xoá tenant (không có, chỉ deactivate) |
| [tenant-schema-lifecycle-slides.html](tenant-schema-lifecycle-slides.html) | 21 slide có animation cho nội dung trên; sơ đồ tuần tự hiện từng bước. Mở offline được; ← → / Space, A hiện hết, P tự chạy, F toàn màn hình |
| [tenant-schema-lifecycle-alt.md](tenant-schema-lifecycle-alt.md) | Bản note đi kèm `tenant-schema-lifecycle-slides-alt.html`. Nội dung **giống hệt** `tenant-schema-lifecycle.md` hiện tại (cùng một bản, được copy sang tên khác) |
| [tenant-schema-lifecycle-slides-alt.html](tenant-schema-lifecycle-slides-alt.html) | Bản slide thứ hai cho cùng nội dung (18 slide, cùng phong cách với `tenant-provisioning-slides.html`). Có 2 slide tương tác: "+ Thêm user / role" làm sáng các bảng được ghi, "Deactivate tenant" cho thấy cái gì đổi và cái gì còn nguyên. ← → / Space, F toàn màn hình |

## Tóm tắt nhanh (2026-10-19)

- **COM = lõi nền tảng** của CLT Office: ký JWT (RS256, chỉ COM giữ private key), quản lý tenant và license menu, phân quyền menu/nút cho mọi module, master data dùng chung, i18n, audit log, phát sự kiện Kafka qua outbox.
- **3 repo:** `com-service` (gRPC :50051, PostgreSQL), `com-bff` (REST `/api/com`, proxy notification, SSE), `com-proto` (hợp đồng gRPC, publish lên npm; bản checkout local cũ hơn package đang dùng 0.14.4).
- **Multi-tenant:** 1 database; `public` dùng chung, mỗi công ty một schema `saas_<co_cd>` clone từ `saas_template_com`.
- **Phụ thuộc:** `acc-service` gọi gRPC vào COM (employee, user, bank, audit); `acc-bff`, `acc-service` và `ntfc-service` xác minh JWT bằng public key; `acc-service`, `ntfc-service` và `hr-x-core` nghe Kafka `*.com.user` / `*.com.tenant`.
- **Frontend:** từ 2026-10-20 màn COM nằm ở repo `com-fe` (trước đó ở `acc-fe/features/admin`).

## Cập nhật

- 2026-10-19: phân tích source `clt-com` lần đầu.
- 2026-10-26: đối chiếu với `acc-spec-kit`; tạo trang tổng quan HTML.
- 2026-10-26: truy vết luồng tạo tenant; phân tích schema-per-tenant vs database-per-tenant; bộ slide.
- 2026-11-12: vòng đời schema tenant (user/role, migration, UAT/PROD, xoá tenant); bộ slide.
