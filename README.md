# Tìm hiểu kiến trúc CLT Office

Thư mục này chứa note, phân tích và sơ đồ để hiểu kiến trúc của hệ thống. Note theo từng tính năng hoặc nghiệp vụ vẫn để ở `../notes/`.

## Cách sắp xếp

Mỗi module hoặc hệ thống con có một thư mục riêng:

```
architecture/
├── README.md            # file này: mục lục
├── com/                 # clt-com: danh tính, tenant, phân quyền, master data
├── acc/                 # clt-accounting (khi bắt đầu tìm hiểu)
├── ntfc/                # clt-ntfc
├── common/              # clt-common: host-fe, thư viện UI dùng chung
└── system/              # bức tranh toàn hệ thống: deployment, Kafka, luồng xuyên module
```

Tên file gợi ý trong mỗi thư mục:
- `<module>-analysis.md`: bản phân tích chính
- `<module>-overview.html`: trang trực quan có sơ đồ, mở bằng trình duyệt
- `<chủ-đề>.md`: note về một chủ đề hẹp, ví dụ `com/tenant-provisioning.md`

## Mục lục

### COM (`clt-com`)
- [com-analysis.md](com/com-analysis.md): phân tích đầy đủ (vai trò, module, luồng request, multi-tenant, rủi ro, lộ trình đọc)
- [com-overview.html](com/com-overview.html): trang tổng quan có sơ đồ. Bản online: https://claude.ai/artifact/TK7rwj9ruT9gHABoxgFmQi
- [login-flow.md](com/login-flow.md): phân tích chi tiết luồng đăng nhập, gọi API, refresh, logout, quên mật khẩu; kèm bảng rủi ro
- [learning-map.md](com/learning-map.md): bản đồ học tập, gồm 50 chủ đề rút ra từ COM, có link tới code, câu tự kiểm tra và ô đánh dấu tiến độ
- [login-flow-slides.html](com/login-flow-slides.html): bản trình chiếu 21 slide có hiệu ứng, mở offline được (phím ← → Space, A hiện hết, P tự chạy, F toàn màn hình)
