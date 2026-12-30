# Bản đồ học tập từ module COM

> Tổng hợp ngày 20/10/2026 từ quá trình phân tích `clt-com` và các repo liên quan (host-fe, acc-fe, acc-bff).
> Mỗi mục gồm **Ở đâu** (link tới code), **Vì sao đáng học**, và một câu **Tự kiểm tra**: trả lời được mà không cần mở code thì coi như đã nắm.
> Đánh dấu `[x]` vào ô khi học xong.
>
> Tài liệu liên quan: [com-analysis.md](com-analysis.md) · [login-flow.md](login-flow.md) · [login-flow-slides.html](login-flow-slides.html) · [com-overview.html](com-overview.html)

**Thứ tự gợi ý:** 1 Kiến trúc → 5 NestJS → 2 Multi-tenant → 3 Xác thực → 4 Bất đồng bộ → 6 Frontend → 7 Nghiệp vụ → 8 Phản mẫu

---

## 1. Kiến trúc hệ thống

- [ ] **1.1 BFF (Backend For Frontend)**
  - Ở đâu: [com-bff/src/app.module.ts](../../clt-com/com-bff/src/app.module.ts) (3 gRPC client: `FactoryPackage`, `AccPackage`, `NtfcPackage`), [com-bff/src/main.ts:23](../../clt-com/com-bff/src/main.ts#L23) (CORS)
  - Vì sao: frontend chỉ cần biết một API. Còn CORS, upload, import/export Excel và kiểm quyền thì gom về tầng biên, không lẫn vào service nghiệp vụ.
  - Tự kiểm tra: com-bff có đọc DB không? (Gợi ý: chỉ để `LISTEN`, không đọc bảng nào.)

- [ ] **1.2 Microservice giao tiếp bằng gRPC + Protobuf**
  - Ở đâu: [com-service/src/main.ts](../../clt-com/com-service/src/main.ts) (`createMicroservice`), [com-service/src/config/grpc-config.ts](../../clt-com/com-service/src/config/grpc-config.ts) (24 package)
  - Vì sao: gọi nội bộ nhanh, có kiểu chặt. Hiểu vì sao com-service không có HTTP.
  - Tự kiểm tra: một method gRPC mới phải khai báo ở những đâu thì BFF mới gọi được?

- [ ] **1.3 Contract-first: hợp đồng API thành package riêng**
  - Ở đâu: [com-proto/package.json](../../clt-com/com-proto/package.json) (`buf generate`, `changesets`), [com-proto/buf.gen.yaml](../../clt-com/com-proto/buf.gen.yaml)
  - Vì sao: quản lý phiên bản hợp đồng giữa nhiều repo. Thực tế đang lệch: clone ở máy 0.8.77, acc-service 0.12.9, com-bff và com-service 0.14.4.
  - Tự kiểm tra: đổi tên một field trong `.proto` thì phải làm gì ở 3 repo?

- [ ] **1.4 Tránh phụ thuộc vòng giữa service**
  - Ở đâu: [com-bff/src/presentations/currencies/acc-currency.service.ts](../../clt-com/com-bff/src/presentations/currencies/acc-currency.service.ts) (đọc comment đầu file)
  - Vì sao: acc-service đã gọi com-service, nên việc kết hợp dữ liệu hai bên phải đặt ở BFF.
  - Tự kiểm tra: vì sao kiểm "tiền tệ đang được chứng từ dùng" không thể nằm trong com-service?

- [ ] **1.5 Micro-frontend (Module Federation)**
  - Ở đâu: [host-fe/vite.config.ts](../../clt-common/host-fe/vite.config.ts), [acc-fe/src/remote/RemoteSessionBridge.tsx](../../clt-accounting/acc-fe/src/remote/RemoteSessionBridge.tsx)
  - Vì sao: thấy cách chia frontend theo module: thư viện dùng chung dạng singleton, profile truyền qua props, zustand cố ý không chia sẻ.
  - Tự kiểm tra: acc-fe lấy access token từ đâu khi chạy trong host-fe?

- [ ] **1.6 Platform module (shared kernel)**
  - Ở đâu: [acc-spec-kit/.specify/memory/constitution.md](../../acc-spec-kit/.specify/memory/constitution.md) (“COM public schema is the source of truth…”)
  - Vì sao: hiểu vì sao SaaS nhiều module cần một tầng nền chung về tenant, user và quyền.
  - Tự kiểm tra: kể 3 thứ mà module Kế toán không tự sở hữu mà phải hỏi COM.

## 2. SaaS đa tenant

- [ ] **2.1 Mỗi tenant một schema**
  - Ở đâu: [helper.ts:16](../../clt-com/com-service/src/module/shared/helper.ts#L16) `getSchemaByUsrCoCd`
  - Vì sao: quyết định kiến trúc cốt lõi của SaaS. COM đã chuyển từ mỗi tenant một DB sang mỗi tenant một schema.
  - Tự kiểm tra: nêu 2 ưu và 2 nhược của schema-per-tenant so với DB-per-tenant.

- [ ] **2.2 Truyền ngữ cảnh tenant theo request**
  - Ở đâu: [tenant-schema.interceptor.ts:107](../../clt-com/com-service/src/middlewares/tenant/tenant-schema.interceptor.ts#L107), [user-context.ts](../../clt-com/com-service/src/utils/user-context.ts)
  - Vì sao: code ở tầng sâu biết request thuộc công ty nào mà không phải truyền tham số qua từng hàm.
  - Tự kiểm tra: liệt kê 3 nguồn lấy `usrCoCd` theo đúng thứ tự ưu tiên.

- [ ] **2.3 Tạo tenant bằng cách clone schema mẫu**
  - Ở đâu: [company.service.ts:1037](../../clt-com/com-service/src/module/companies/company.service.ts#L1037) `genDBForNewCompany`, [company.service.ts:1078](../../clt-com/com-service/src/module/companies/company.service.ts#L1078) `CREATE TABLE … INCLUDING ALL`, [access-role.service.ts:1088](../../clt-com/com-service/src/module/access-roles/access-role.service.ts#L1088) nơi gọi tới
  - Vì sao: quy trình onboarding khách hàng mới của SaaS. Gồm cả việc phát lại event khi schema đã tồn tại ([company.service.ts:1064](../../clt-com/com-service/src/module/companies/company.service.ts#L1064)).
  - Tự kiểm tra: `CREATE TABLE LIKE` có copy dữ liệu không? COM xử lý dữ liệu danh mục thế nào?

- [ ] **2.4 Làm sạch tên schema để chống SQL injection**
  - Ở đâu: [helper.ts:19](../../clt-com/com-service/src/module/shared/helper.ts#L19)
  - Vì sao: tên bảng và schema không truyền được qua tham số `$1`, phải tự lọc ký tự.
  - Tự kiểm tra: vì sao không viết được `SELECT * FROM $1.com_usr`?

- [ ] **2.5 Phạm vi platform và phạm vi tenant**
  - Ở đâu: [platform-operator.guard.ts](../../clt-com/com-bff/src/common/guards/platform-operator.guard.ts), [cross-tenant.guard.ts](../../clt-com/com-bff/src/common/guards/cross-tenant.guard.ts)
  - Vì sao: tách người vận hành nền tảng khỏi admin của một công ty, để không lộ dữ liệu chéo tenant.
  - Tự kiểm tra: `CrossTenantGuard` khác `PlatformOperatorGuard` ở điểm nào?

## 3. Xác thực và bảo mật

- [ ] **3.1 JWT RS256 (khoá bất đối xứng)**
  - Ở đâu: [auth.module.ts:22](../../clt-com/com-service/src/module/auths/auth.module.ts#L22), [acc-bff/src/auth/jwt-auth.service.ts](../../clt-accounting/acc-bff/src/auth/jwt-auth.service.ts)
  - Vì sao: chỉ bên phát token giữ private key, mọi service khác verify bằng public key.
  - Tự kiểm tra: acc-bff bị lộ thì kẻ tấn công có tự ký được token không?

- [ ] **3.2 Access token ngắn + refresh token dài**
  - Ở đâu: [auth.service.ts:209](../../clt-com/com-service/src/module/auths/auth.service.ts#L209) `login`
  - Vì sao: cân bằng giữa bảo mật và trải nghiệm: access 5 phút, refresh 1 hoặc 30 ngày.
  - Tự kiểm tra: tick Remember me thì thay đổi gì, và không thay đổi gì?

- [ ] **3.3 Xoay refresh token và chống dùng lại**
  - Ở đâu: [auth.service.ts:507](../../clt-com/com-service/src/module/auths/auth.service.ts#L507) `refreshToken`, [auth.service.ts:614](../../clt-com/com-service/src/module/auths/auth.service.ts#L614) `replayRotation`, [token-store.service.ts:282](../../clt-com/com-service/src/module/auths/token-store.service.ts#L282) `consume` (`DELETE … RETURNING`)
  - Vì sao: thao tác nguyên tử để token chỉ dùng được một lần. Cửa sổ phát lại 30 giây là bản sửa lỗi thực tế (BUG519).
  - Tự kiểm tra: vì sao phải dùng `DELETE … RETURNING` thay vì `SELECT` rồi mới `DELETE`?

- [ ] **3.4 Thu hồi JWT dù JWT là stateless**
  - Ở đâu: [auth.service.ts:644](../../clt-com/com-service/src/module/auths/auth.service.ts#L644) `logout`, [token-store.service.ts:219](../../clt-com/com-service/src/module/auths/token-store.service.ts#L219) `getTokensNotBefore`
  - Vì sao: JWT không tự thu hồi được. COM dùng blacklist theo `jti` và mốc `notBefore`.
  - Tự kiểm tra: vì sao `DEACTIVATED` chỉ cần sống 6 phút?

- [ ] **3.5 Nhầm loại token (refresh dùng thay access)**
  - Ở đâu: [auth.service.ts:682](../../clt-com/com-service/src/module/auths/auth.service.ts#L682) `verifyToken` (có kiểm), [jwt-auth.service.ts](../../clt-accounting/acc-bff/src/auth/jwt-auth.service.ts) (thiếu kiểm)
  - Vì sao: hai loại token ký chung một khoá. Thiếu một dòng kiểm `type` là refresh token dùng được như access token.
  - Tự kiểm tra: tự vẽ lại bảng "ai kiểm gì" ở mục 6 của [login-flow.md](login-flow.md).

- [ ] **3.6 Chống dò tài khoản**
  - Ở đâu: [auth.service.ts:81](../../clt-com/com-service/src/module/auths/auth.service.ts#L81) `throwLoginError` và các chỗ dùng `INVALID_CREDENTIALS`
  - Vì sao: không để kẻ tấn công biết công ty hay email nào có thật.
  - Tự kiểm tra: những trường hợp nào cùng trả về `INVALID_CREDENTIALS`?

- [ ] **3.7 Khoá tài khoản khi đoán mật khẩu**
  - Ở đâu: [auth.service.ts:47](../../clt-com/com-service/src/module/auths/auth.service.ts#L47), [token-store.service.ts:126](../../clt-com/com-service/src/module/auths/token-store.service.ts#L126) `incrementFailedLoginAttempts`
  - Vì sao: cách đếm theo cửa sổ cố định bằng một câu `INSERT … ON CONFLICT`, và mặt trái là ai cũng có thể cố tình khoá tài khoản người khác.
  - Tự kiểm tra: cửa sổ cố định và cửa sổ trượt khác nhau thế nào?

- [ ] **3.8 Fail-open hay fail-closed**
  - Ở đâu: bộ đếm lỗi đăng nhập (fail open) trong `login`; `verifyToken` (fail closed); [acc-currency.service.ts](../../clt-com/com-bff/src/presentations/currencies/acc-currency.service.ts) (fail closed)
  - Vì sao: khi phụ thuộc bị lỗi thì cho qua hay chặn là quyết định có chủ đích, và code có comment giải thích từng chỗ.
  - Tự kiểm tra: vì sao bộ đếm sai mật khẩu lại chọn fail open?

- [ ] **3.9 Link đặt lại mật khẩu an toàn**
  - Ở đâu: [password-link.service.ts](../../clt-com/com-service/src/module/auths/password-link.service.ts), [auth.service.ts:896](../../clt-com/com-service/src/module/auths/auth.service.ts#L896) `resetPassword`, [password-policy.ts](../../clt-com/com-service/src/module/shared/password-policy.ts)
  - Vì sao: token ngẫu nhiên, có TTL, kiểm trước rồi mới xoá, đổi xong thì thu hồi mọi phiên.
  - Tự kiểm tra: vì sao token chỉ bị xoá sau khi mọi kiểm tra đã đạt?

- [ ] **3.10 Phân quyền RBAC theo menu và nút**
  - Ở đâu: [permission.guard.ts:20](../../clt-com/com-bff/src/common/guards/permission.guard.ts#L20), [permission-map.ts](../../clt-com/com-bff/src/common/config/permission-map.ts)
  - Vì sao: mô hình phân quyền điển hình của ERP, kèm bẫy tra luật theo tên hàm handler.
  - Tự kiểm tra: đổi tên một hàm trong controller thì quyền của endpoint đó ra sao?

- [ ] **3.11 So sánh chuỗi bí mật an toàn**
  - Ở đâu: [grpc-jwt.guard.ts:5](../../clt-com/com-service/src/module/auths/infrastructure/grpc/guards/grpc-jwt.guard.ts#L5) `timingSafeEqual`
  - Vì sao: chống tấn công đo thời gian khi so service token.
  - Tự kiểm tra: vì sao `a === b` không an toàn với chuỗi bí mật?

- [ ] **3.12 Quản lý secret**
  - Ở đâu: [com-service/src/config/load.ts:32](../../clt-com/com-service/src/config/load.ts#L32)
  - Vì sao: có cả mẫu đúng (config JSON tách theo môi trường) lẫn phản mẫu (khoá giải mã viết cứng trong source).
  - Tự kiểm tra: ai có Docker image thì giải mã được `DB_PASSWORD` không?

## 4. Dữ liệu, độ tin cậy và bất đồng bộ

- [ ] **4.1 Transactional Outbox**
  - Ở đâu: [docs/com-event-outbox.md](../../clt-com/com-service/docs/com-event-outbox.md), [com-outbox.service.ts:51](../../clt-com/com-service/src/module/common-outbox/com-outbox.service.ts#L51), [com-outbox-publisher.job.ts](../../clt-com/com-service/src/module/common-outbox/com-outbox-publisher.job.ts)
  - Vì sao: ghi DB rồi gửi Kafka mà không mất event khi một trong hai bước lỗi.
  - Tự kiểm tra: Kafka sập 10 phút thì event `user.created` có bị mất không? Vì sao?

- [ ] **4.2 Kafka: tên topic, key giữ thứ tự, DLT, consumer idempotent**
  - Ở đâu: [hrm-employee.consumer.ts:12](../../clt-com/com-service/src/module/hrm-employee-sync/hrm-employee.consumer.ts#L12)
  - Vì sao: kiến thức cơ bản khi làm event-driven: thử lại 3 lần rồi chuyển sang `.DLT`, các message cùng key giữ đúng thứ tự.
  - Tự kiểm tra: vì sao key là `coCd:entityKey`?

- [ ] **4.3 Saga cho giao dịch phân tán**
  - Ở đâu: [common-saga.service.ts:30](../../clt-com/com-service/src/module/common-saga/common-saga.service.ts#L30)
  - Vì sao: theo dõi một nghiệp vụ trải qua nhiều service và bù trừ khi có bước hỏng.
  - Tự kiểm tra: `MarkCompensated` khác `MarkFailed` thế nào?

- [ ] **4.4 Job định kỳ an toàn**
  - Ở đâu: [exchange-rate-sync.job.ts:56](../../clt-com/com-service/src/module/currencies/exchange-rate-sync.job.ts#L56), [audit-log-purge.job.ts](../../clt-com/com-service/src/module/audit-log/audit-log-purge.job.ts)
  - Vì sao: `waitForCompletion`, cron chạy mỗi phút nhưng chỉ làm việc khi qua giờ cấu hình, cache chỉ để đi tắt chứ không phải nguồn sự thật.
  - Tự kiểm tra: service khởi động lại giữa ngày thì tỷ giá có bị lấy trùng không?

- [ ] **4.5 Audit log có IP thật của client**
  - Ở đâu: [grpc-metadata.factory.ts:24](../../clt-com/com-bff/src/common/grpc/grpc-metadata.factory.ts#L24)
  - Vì sao: gRPC không biết IP trình duyệt, nên phải truyền từ tầng biên.
  - Tự kiểm tra: đi qua nginx thì IP lấy từ header nào?

- [ ] **4.6 Realtime bằng Postgres LISTEN/NOTIFY → SSE**
  - Ở đâu: [ntfc-realtime.service.ts:28](../../clt-com/com-bff/src/presentations/notification-inbox/ntfc-realtime.service.ts#L28), [docs/realtime-in-app-notifications.md](../../clt-com/com-bff/docs/realtime-in-app-notifications.md)
  - Vì sao: thông báo realtime mà không cần thêm Redis hay WebSocket server.
  - Tự kiểm tra: Postgres không hỗ trợ LISTEN theo wildcard, vậy COM định tuyến tới từng user bằng cách nào?

- [ ] **4.7 TypeORM: migration, seeder, naming strategy, transaction**
  - Ở đâu: [database/data-source.ts](../../clt-com/com-service/src/database/data-source.ts), [README.md mục 5b](../../clt-com/com-service/README.md)
  - Vì sao: quy trình thay đổi DB có kiểm soát; migration không bao giờ tự động chạy.
  - Tự kiểm tra: vì sao không đổi tên class của một migration đã chạy?

- [ ] **4.8 Lỗi múi giờ của driver pg**
  - Ở đâu: [com-service/src/main.ts:14](../../clt-com/com-service/src/main.ts#L14)
  - Vì sao: lỗi lệch 7 giờ kinh điển với cột `timestamp without time zone` trên server UTC+7.
  - Tự kiểm tra: OID 1114 là kiểu dữ liệu gì?

## 5. NestJS và Node.js chuyên sâu

- [ ] **5.1 Thứ tự middleware → guard → interceptor → pipe → handler → filter**
  - Ở đâu: [com-bff/src/app.module.ts:420](../../clt-com/com-bff/src/app.module.ts#L420), [request-context.middleware.ts](../../clt-com/com-bff/src/infrastructure/middleware/request-context.middleware.ts)
  - Vì sao: token phải được lưu trước khi guard chạy, nên chỗ đó phải là middleware.
  - Tự kiểm tra: vì sao `RequestContextMiddleware` không thể viết thành interceptor?

- [ ] **5.2 AsyncLocalStorage và bẫy context bị đè**
  - Ở đâu: [http-context.interceptor.ts:22](../../clt-com/com-bff/src/common/interceptors/http-context.interceptor.ts#L22), [request-context.service.ts](../../clt-com/com-bff/src/common/interceptors/request-context.service.ts)
  - Vì sao: interceptor gọi `run()` mở context mới đè lên context của middleware. Quên copy field nào thì mất field đó.
  - Tự kiểm tra: vì sao `language` phải được đọc lại trong interceptor?

- [ ] **5.3 Chuyển mã lỗi giữa gRPC và HTTP**
  - Ở đâu: [grpc-exception.filter.ts:4](../../clt-com/com-bff/src/infrastructure/filters/grpc-exception.filter.ts#L4), [httpExceptionFilter.ts](../../clt-com/com-service/src/middlewares/exceptions/httpExceptionFilter.ts)
  - Vì sao: một bẫy thật: `RpcException` mang chuỗi, không có `code`, trở thành gRPC UNKNOWN rồi thành HTTP 500.
  - Tự kiểm tra: `invalidRefreshToken()` làm gì khác để ra đúng 401?

- [ ] **5.4 Cấu hình gRPC client cho môi trường thật**
  - Ở đâu: [com-bff/src/app.module.ts:311](../../clt-com/com-bff/src/app.module.ts#L311)
  - Vì sao: không có keepalive và backoff ngắn thì backend chết sẽ làm mọi request lỗi tới 120 giây.
  - Tự kiểm tra: `keepalive_permit_without_calls` dùng để làm gì?

- [ ] **5.5 ValidationPipe và DTO**
  - Ở đâu: [grpc-auth.controller.ts](../../clt-com/com-service/src/module/auths/grpc-auth.controller.ts) (`@UsePipes` với `whitelist`), [com-bff/src/main.ts](../../clt-com/com-bff/src/main.ts) (không có pipe global)
  - Vì sao: decorator trên DTO chỉ có tác dụng khi có pipe chạy.
  - Tự kiểm tra: `whitelist: true` làm gì với field `coCd` gửi kèm trong body login?

## 6. Quản lý phiên ở frontend

- [ ] **6.1 localStorage + Bearer hay cookie**
  - Ở đâu: [host-fe/src/lib/auth-tokens.ts](../../clt-common/host-fe/src/lib/auth-tokens.ts), [host-fe/src/lib/http.ts](../../clt-common/host-fe/src/lib/http.ts)
  - Vì sao: đánh đổi có thật: tránh xung đột cookie giữa các cổng trên cùng host, nhưng lộ token khi có XSS.
  - Tự kiểm tra: cookie `httpOnly` chống được loại tấn công nào mà localStorage không chống được?

- [ ] **6.2 Refresh chủ động và phối hợp nhiều tab**
  - Ở đâu: [token-refresh-scheduler.ts:23](../../clt-common/host-fe/src/lib/token-refresh-scheduler.ts#L23), [auth-refresh.ts:27](../../clt-common/host-fe/src/lib/auth-refresh.ts#L27) (Web Lock), [acc-fe token-refresh-scheduler.ts](../../clt-accounting/acc-fe/src/lib/token-refresh-scheduler.ts)
  - Vì sao: N tab không được cùng đốt một refresh token dùng một lần.
  - Tự kiểm tra: tính lại vì sao host-fe đang refresh mỗi 10 giây.

- [ ] **6.3 Lệch danh tính giữa các tab (409)**
  - Ở đâu: [session-identity.ts:58](../../clt-com/com-bff/src/common/guards/session-identity.ts#L58), [acc-fe/src/lib/auth-refresh.ts](../../clt-accounting/acc-fe/src/lib/auth-refresh.ts)
  - Vì sao: khái niệm "tab nghĩ mình là A nhưng token thuộc về B". Hiện mới làm một nửa, chưa nối vào guard.
  - Tự kiểm tra: vì sao chọn 409 thay vì 401 hay 403?

## 7. Kiến thức nghiệp vụ ERP

- [ ] **7.1 Master data dùng chung**
  - Ở đâu: [administrative/catalog-defs.ts](../../clt-com/com-service/src/module/administrative/catalog-defs.ts), [vietcombank-rate.provider.ts](../../clt-com/com-service/src/module/currencies/vietcombank-rate.provider.ts), [employee.service.ts](../../clt-com/com-service/src/module/employees/employee.service.ts), [organization.service.ts](../../clt-com/com-service/src/module/organizations/organization.service.ts)
  - Vì sao: xương sống của mọi ERP; module Kế toán phụ thuộc trực tiếp.
  - Tự kiểm tra: vì sao không được xoá một mã tiền tệ mà chứng từ kế toán đang dùng?

- [ ] **7.2 Ngôn ngữ dự phòng theo tầng**
  - Ở đâu: [auth.service.ts:770](../../clt-com/com-service/src/module/auths/auth.service.ts#L770) `resolveLanguage`
  - Vì sao: i18n cho SaaS nhiều nước: user → công ty → hệ thống → `en`.
  - Tự kiểm tra: công ty đặt ngôn ngữ `ko` nhưng `ko` đang bị tắt thì user thấy ngôn ngữ nào?

- [ ] **7.3 Chuyển khách hàng từ hệ thống cũ sang**
  - Ở đâu: [seeders/seed-seoyoung.ts](../../clt-com/com-service/src/database/seeders/seed-seoyoung.ts), [README.md mục 5b](../../clt-com/com-service/README.md)
  - Vì sao: Oracle → Postgres (Ora2Pg), ánh xạ mã `SY ↔ 10`, user "shadow" và user "authoritative".
  - Tự kiểm tra: vì sao dòng user "shadow" trong `public.com_usr` có `usr_pwd` rỗng?

- [ ] **7.4 Quy ước đặt tên viết tắt**
  - Ở đâu: [entities/company.entity.ts](../../clt-com/com-service/src/entities/company.entity.ts), [entities/admin-user.entity.ts](../../clt-com/com-service/src/entities/admin-user.entity.ts)
  - Vì sao: phong cách đặt tên của ERP CLV và Hàn Quốc (`co_cd`, `usr_co_cd`, `co_dmn`, `evnt_otbx`); quen rồi thì đọc schema nhanh hơn nhiều.
  - Tự kiểm tra: đoán nghĩa của `rsgnt_dt`, `bklst_flg`, `empe_cd`.

## 8. Bài học từ lỗi thật (phản mẫu)

- [ ] **8.1 Sai thứ tự thao tác**: logout xoá token trước khi gọi API → [host-fe/src/services/api/auth.ts:189](../../clt-common/host-fe/src/services/api/auth.ts#L189), [acc-fe/src/services/api/auth.ts](../../clt-accounting/acc-fe/src/services/api/auth.ts)
- [ ] **8.2 Cấu hình lệch giữa các repo**: token sống 5 phút ([auth.module.ts:22](../../clt-com/com-service/src/module/auths/auth.module.ts#L22)) nhưng frontend tính theo 30 phút ([token-refresh-scheduler.ts:23](../../clt-common/host-fe/src/lib/token-refresh-scheduler.ts#L23))
- [ ] **8.3 Comment và tài liệu lỗi thời**: comment nói cookie, README mô tả mỗi tenant một DB. Code là nguồn sự thật duy nhất.
- [ ] **8.4 Cửa hậu cho dev lọt vào code chạy thật**: [grpc-jwt.guard.ts:36](../../clt-com/com-service/src/module/auths/infrastructure/grpc/guards/grpc-jwt.guard.ts#L36) `mock-jwt-token-for-*`
- [ ] **8.5 Các lớp phòng thủ kiểm không đồng đều**: hệ thống chỉ mạnh bằng lớp yếu nhất (acc-bff)
- [ ] **8.6 Bypass "tạm thời"**: [permission-map.ts:4](../../clt-com/com-bff/src/common/config/permission-map.ts#L4)
- [ ] **8.7 Service quá lớn**: [admin-user.service.ts](../../clt-com/com-service/src/module/admin-users/admin-user.service.ts) dài 2237 dòng

Với mỗi phản mẫu, tự trả lời: lỗi này lẽ ra bị bắt ở đâu (review, test, lint, kiến trúc), và sửa thế nào cho bền.
