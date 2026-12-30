# COM — đối chiếu spec (acc-spec-kit Sprint 1 & 2) với source code hiện tại

> Ngày đối chiếu: 2026-10-26. Code là chuẩn cho "hành vi hiện tại"; spec có thể đã outdate.
> Chỉ đọc source (static), **không chạy** test/build/app. Các mục "Rủi ro" là suy luận từ code, cần test để khẳng định.
>
> Viết tắt: `S` = `clt-com/com-service/src`, `B` = `clt-com/com-bff/src`, `N` = `clt-ntfc/ntfc-service/src`.
> Spec gốc: `acc-spec-kit/specs/001-accounting-sprint1-foundation`, `acc-spec-kit/specs/002-accounting-sprint2-tenant-admin`.

## 0. Spec nói COM là gì

- Constitution (`acc-spec-kit/.specify/memory/constitution.md`): "Auth/COM" là một module độc lập; **COM public schema là source of truth** cho tenant / company / module / owner user / license. Mỗi tenant có schema riêng trong DB của từng module mà tenant đã mua.
- Sprint 1 giao cho COM: login/logout, change/reset/forgot password, file storage, email/notification (qua com-bff), currencies & exchange rate.
- Sprint 2 giao cho COM: Tenants Management (platform operator), Company Management (tenant admin: profile, users, roles, menus, role-menu, user-role, employees), Common Master Data (org chart, common data, administrative data), audit log, login validation (tenant inactive, module hết hạn), cảnh báo limit/trial.

## 1. Điểm khác ở mức kiến trúc

| Spec / tài liệu nói | Code hiện tại | Bằng chứng |
|---|---|---|
| Sprint 1/2 Assumptions: schema-per-tenant là việc của **Phase 2**, ngoài phạm vi | Đã chạy schema-per-tenant: 1 DB, schema `saas_<co_cd>` clone từ template | `S/module/companies/company.service.ts:1037-1086` |
| README com-service: mỗi tenant 1 database `saas_<schema>`, `CREATE DATABASE ... TEMPLATE` | Clone **schema** (`CREATE SCHEMA` + `CREATE TABLE ... LIKE`) | như trên |
| Màn admin COM nằm trong acc-fe (plan các spec) | Từ 2026-10-20 đã chuyển sang repo **com-fe** (không có trong workspace) | acc-fe commits `0018cd5e` "move COM screens out of acc-fe into com-fe", `8b2b01dc`, `752ef731` |
| Grant module/menu sync vào schema tenant | Grant chỉ ở `public.com_acc_mnu` (`vld_from`/`vld_to` theo **từng menu**); schema tenant chỉ có `com_acc_role` tham chiếu `acc_id` | `company.service.ts:307-350`; `S/module/access-roles/access-role.service.ts:1071-1079` |
| Tạo tenant all-or-nothing (saga), gồm bucket + schema module + 25 danh mục ACC | Lỗi bucket/folder chỉ log rồi bỏ qua; ACC/HRM provision **bất đồng bộ** qua Kafka `tenant.module_granted`, không có compensation | `company.service.ts:133-156, 411-422, 1159-1197` |
| Constitution IX: mọi gRPC call phải verify tenant/identity | `GrpcJwtGuard` nhận `mock-jwt-token-for-<id>` không verify | `S/module/auths/infrastructure/grpc/guards/grpc-jwt.guard.ts:36-47` |
| Constitution III: không service/BFF nào đọc DB của module khác | com-bff mở `pg LISTEN ntfc_in_app` vào Postgres của ntfc cho SSE | `B/presentations/notification-inbox/ntfc-realtime.service.ts` |
| Spec ghi "chỉ role có permission mới thao tác" (hầu hết spec Sprint 2) | `permission-map.ts` để `bypass:true` cho role/user mutations; Employee, Organization, Administrative, tenant-menus, PUT `/companies/profile` **không có rule** → `PermissionGuard` cho qua | `B/common/config/permission-map.ts:4-101`; `B/common/guards/permission.guard.ts:22-23` |

## 2. Auth / password (Sprint 1: login-logout-flow, change-reset-forgot-password)

| Spec nói | Code làm | Bằng chứng |
|---|---|---|
| Lỗi login chung chung, không lộ account | Kiểm `usr_sts` / `is_locked` **trước** khi so password → sai password vẫn nhận `USER_INACTIVE` / `USER_BLOCKED` | `S/module/auths/auth.service.ts:291-298` |
| Validate tenant inactive **sau** khi credentials hợp lệ (Sprint 2 FR-007) | Trả `TENANT_INACTIVE` ngay sau khi tìm company, trước bước tìm user | `auth.service.ts:214-226` |
| Session hết hạn theo idle timeout | Không có idle timeout; access 5 phút + refresh 1 ngày / 30 ngày (rememberMe), hạn tuyệt đối | `S/module/auths/auth.module.ts:22`; `auth.service.ts:43-44, 573-580` |
| Logout luôn kết thúc session | `/auth/logout` không `@Public`; access token hết hạn → 401, refresh token không bị revoke | `B/presentations/auths/auths.controller.ts:73-80` |
| Forgot password không tiết lộ email có tồn tại | Trả `{success:false,type:'NOT_FOUND'}` vs `{success:true}`; FE hiển thị khác nhau | `auth.service.ts:829, 851`; `clt-common/host-fe/src/features/forgot-password/index.tsx:68-80` |
| Password policy áp cho mọi change | Tự đổi mật khẩu (`changePassword`) **không** kiểm policy ở backend | `S/module/admin-users/admin-user.service.ts:1255-1307` |
| Một policy duy nhất | 3 bộ rule: reset/forgot 8–16; admin đổi hộ 8–64; FE 8–64 | `S/module/shared/password-policy.ts:4-15`; `admin-user.service.ts:1320-1328` |
| Email kèm mật khẩu tạm (reset / owner / employee) | Gửi **link đặt mật khẩu** (forgot 15 phút, admin reset/welcome 24h) qua Kafka outbox → ntfc | `S/module/auths/password-link.service.ts:7,13,45-60` |
| Request reset nhiều lần (edge case) | Token cũ vẫn dùng được đến khi hết TTL | `token-store.service.ts:146-152` |
| (không có trong spec) | Lockout 5 lần sai / 15 phút (TODO "confirm with BA"); chặn login theo trạng thái Employee; cờ `mustChangePwd` | `auth.service.ts:46-48, 106-129, 467-485` |

## 3. Tenant / licensing / login (Sprint 2: tenants-management, login, cảnh báo)

| Spec nói | Code làm | Bằng chứng |
|---|---|---|
| Tạo tenant ở trạng thái Inactive được | Thất bại: tạo owner cho tenant inactive bị chặn | `access-role.service.ts:1107,1249`; `admin-user.service.ts:616-618` |
| Chặn xóa Owner **cuối cùng** | Đếm mọi user chưa xóa của company (không lọc `is_adm`) → vẫn xóa được owner cuối | `admin-user.service.ts:1418-1428` |
| Username owner duy nhất toàn hệ thống | Chỉ duy nhất trong company | `admin-user.service.ts:620-637` |
| Audit tạo/sửa/xóa Owner | Không ghi audit | `admin-user.service.ts:601-744, 757-856, 1411-1458` |
| Owner có quyền cao nhất + nhóm Admin ACC | SYS_ADMIN chỉ có menu COM; role DEFAULT (các module khác) **không gán** cho owner | `access-role.service.ts:1097-1135`; `S/module/roles/role.constant.ts:8-23` |
| Tên tenant ≤255, địa chỉ bắt buộc, mã chỉ chữ/số | coNm ≤80, coAddr optional, mã cho `_`/`-`; thêm rule email công ty unique | `S/module/companies/dto/create-company-dto.ts`; `company.service.ts:236-253` |
| Đến ngày ≥ từ ngày; ACC bắt buộc chế độ kế toán + kỳ 12 tháng | Không validate ngày ở server; payload `accounting` sai bị bỏ qua im lặng | `company.service.ts:259-263`; `S/module/companies/accounting-init.ts:3,38-50` |
| Deactivate user thì giảm số đếm limit | User Inactive vẫn tính vào limit (có comment cố ý) | `S/module/companies/tenant-limit.service.ts:102-115` |
| Cảnh báo chỉ cho module **trial** | Không có khái niệm trial; mọi grant có `vld_to` ≤7 ngày = `expiring`; `vld_from` tương lai cũng bị chặn | `company.service.ts:550-566`; `S/module/access-menu/access-menu.service.ts:49-52` |
| Module hết hạn không chặn login | ✅ khớp — chặn ở CheckUserPermission + ẩn menu | `access-menu.service.ts:32-60, 108-116` |
| Audit catalog quản lý bằng Common Data | Enum hard-code; thêm 5 area ngoài spec | `S/module/audit-log/audit-log.constant.ts` |
| Chỉ Company Admin xem audit tenant | API chỉ có `AuthGuard` | `B/presentations/audit-log/audit-log.controller.ts:19` |
| Master menu: module của menu bất biến; xóa bị chặn nếu còn role-menu | Page **chuyển được sang module khác**; xóa được với `force=true` (xóa grant/role-menu/override ở mọi schema) | `S/module/menus/menu.service.ts:577-630, 846-904` |
| Export Excel Tenant / Owner User | Không có endpoint | `B/presentations/companies`, `B/presentations/admin-users` |

## 4. Company Management / RBAC / Master data (Sprint 2)

| Spec nói | Code làm | Bằng chứng |
|---|---|---|
| Users: xóa mềm, chỉ khi chưa từng login | Xóa **cứng** `<schema>.com_usr` + `com_usr_role`, không kiểm `last_login_dt` | `admin-user.service.ts:266-280, 1863-1908` |
| Users: reactivate kiểm limit | Không kiểm | `admin-user.service.ts:963-966` |
| Users: Owner view-only; Email read-only khi đã map Employee | Backend không chặn | `admin-user.service.ts:858-1197, 1052` |
| Users: Name ≤255, Email bắt buộc + format | DTO Name ≤39, Email optional | `S/module/admin-users/dto/add-user.dto.ts:26-76` |
| Users: import/export Excel | Không có route | `B/presentations/users/users.controller.ts` |
| Roles: chỉ tên + mô tả | Bắt buộc thêm `role_cd`; có Copy Role; update không kiểm trùng tên | `S/module/roles/role.service.ts:91-103, 267-372, 475-592` |
| Role-Menus: Tenant Admin sửa được menu SYS_ADMIN | Chặn với tất cả | `access-role.service.ts:712-719` |
| Role-Menus: chặn menu module không license | Chỉ kiểm grant tồn tại, không kiểm hiệu lực | `access-role.service.ts:699-704` |
| Employees: Company Email không bắt buộc | Bắt buộc | `S/module/employees/employee.constants.ts:149` |
| Employees: import độc lập từng dòng | Có lỗi là từ chối cả file; lưu tuần tự không transaction | `B/presentations/employees/employee-import.service.ts:273-341` |
| Administrative: 8 catalog, bỏ District, dùng chung toàn hệ thống | 11 catalog (còn District, Bank Branch, Terminal), **mỗi tenant 1 bản** | `S/module/administrative/catalog-defs.ts:46-228` |
| Administrative: import thêm/cập nhật; chặn xóa khi được tham chiếu | Import chỉ insert, lỗi là từ chối cả lượt; chỉ chặn khi còn con | `B/presentations/administrative/administrative-import.service.ts:14-16, 210-218`; `S/module/administrative/administrative.service.ts:151-164` |
| Common Data: master toàn hệ thống | Khóa `(co_id, mst_cd)`; provisioning tạo master riêng tenant (`EMP_ACCT_ROLE`, `ORG_TP`); xóa cứng không kiểm tham chiếu; không audit | `S/entities/com-mst-cd.entity.ts:10-13`; `S/module/master-codes/master-code.service.ts:85-89` |
| Org chart: không đề cập mã đơn vị | Bắt buộc `orz_cd` unique; xóa mềm; phải deactivate con trước | `S/module/organizations/organization.service.ts:229-238, 355, 416-436` |
| Company Profile: chỉ người có quyền sửa | `canEdit: true` cố định; PUT không có rule phân quyền | `company.service.ts:708` |

## 5. Currencies / Banks (Sprint 1: configuration-currencies, banking-banks)

| Spec nói | Code làm | Bằng chứng |
|---|---|---|
| Get Exchange Rate không bao giờ ghi đè MANUAL/FILE | Có `overwriteManual` cho phép ghi đè (qua popup xác nhận) | `S/module/currencies/grpc-currency.controller.ts:113-119`; `exchange-rate-sync.service.ts:343-360` |
| acc-service dùng gRPC COM `GetEffectiveRate` | B20 + Sales Customer Receipt vẫn đọc bảng legacy `AC_EXCH_RATE_T`; acc-service vẫn đọc `SY_USE_EXCH_T` | `clt-accounting/acc-service/.../effective-rate.ts:44-68`; `slip-name-lookup.repository.ts:258-271` |
| Mặc định `VND, USD, KRW, EUR, JPY`; `dcml_dgt_cnt` theo catalog | `['VND','USD','KRW','JPY','CNY']`; INSERT không set `dcml_dgt_cnt` → mặc định 2 | `S/module/currencies/currency.constant.ts:113`; `company.service.ts:1148-1156` |
| Route ghi tỷ giá nằm trong permission map | Chỉ create/update/delete currency có rule; PUT rates / sync / clone / import không | `B/common/config/permission-map.ts:171-190` |
| "Hôm nay" theo múi giờ tenant | Theo đồng hồ server | `S/module/currencies/exchange-rate.service.ts:85-90` |
| `IsDateBookLocked.date` dạng `yyyy-MM-dd` | BFF gửi `YYYYMMDD` | `B/presentations/currencies/acc-book-lock.service.ts:59-60` |
| Audit cả xóa tỷ giá / CRUD currency | Không audit | `S/module/currencies/currency.service.ts:290-296` |
| Menu "Cấu hình > Loại tiền & Tỷ giá" trong acc-fe | Menu `COM_SYS_002` dưới `COM_GRP_ADM`; màn hình đã chuyển sang com-fe | `S/database/seeders/seed-currency-menu-move.ts:6-7, 45-49` |
| Banks: một danh mục ngân hàng, chặn xóa khi còn bank account | 2 danh mục song song: COM `com_bank`/`com_bank_brnc` và ACC `SY_BANK_T`; COM chỉ chặn khi còn chi nhánh | `S/module/administrative/administrative.service.ts:151-161`; acc `bank.service.ts:24-49` |
| Thông báo admin khi job tỷ giá lỗi/lệch >10% | Chỉ có `Logger` | `exchange-rate-sync.service.ts:461-471` |

## 6. Notification / File storage (Sprint 1)

| Spec nói | Code làm | Bằng chứng |
|---|---|---|
| com-bff gọi `SendDirectEmail` cho forgot password (`coCd:'CLT'`) | com-service ghi Kafka outbox `user.forgot_password`; ntfc consume rồi tự gửi | `S/module/auths/auth.service.ts:861-878`; `N/kafka/kafka.service.ts:35-41, 267-275` |
| ntfc-proto bump 1.1.0 (minor) | Phát hành patch 1.0.1 / 1.0.2; consumers pin 1.0.2 | `B/../package.json:36` |
| Seed 2 platform-managed types | 3 types (thêm `COM_USER_RESET_PASSWORD`) | `N/config/platform-managed-types/platform-managed-types.seeder.ts:18-30` |
| Notification Types chỉ Platform Operator | Seeder cấp cả menu `notification-types` cho role tenant SAMBU; POST/PUT/DELETE không có `PlatformOperatorGuard` | `S/database/seeders/seed-sambu-notification-access.ts:59-66`; `B/presentations/notification-type/notification-type.controller.ts:83-104` |
| Ghi trạng thái sent/failed | Email account (forgot/reset/welcome) đi `DirectEmailService`: không retry, không lưu trạng thái | `N/modules/delivery/direct-send/direct-email.service.ts:26-34, 75-83` |
| File gắn với record Accounting (BP, invoice) | `RESOURCE_TYPE` chỉ EMPLOYEE / COMPANY / MENU / ITEM | `S/module/files/file.constants.ts:17-23` |
| Luôn chặn file vượt size/type | `sizeBytes`/`contentType` do client tự khai, optional; `confirmUpload` không kiểm lại | `S/module/files/file.service.ts:121,127,279-300` |

## 7. Rủi ro bảo mật (suy luận từ code, chưa test)

1. **Tenant tự nâng limit / tự đổi trạng thái:** `PUT /api/com/companies/profile` spread nguyên body vào `UpdateCompanyRequest` (proto có `max_usr`, `max_role`), controller không có `ValidationPipe`, route không có permission rule; service ghi `maxUsr`/`maxRole`/`useFlg` nếu có. — `B/presentations/companies/companies.controller.ts:120-139`; `S/module/companies/company.service.ts:767-808`.
2. **Đổi/reset mật khẩu user khác (có thể chéo tenant):** `PUT /admin-users/change-password`, `POST /admin-users/reset-password` không có `PlatformOperatorGuard`, permission `bypass:true`; service lấy tenant từ user đích. — `B/presentations/admin-users/admin-users.controller.ts:68-83`; `S/module/admin-users/admin-user.service.ts:1308-1409`.
3. **Account / tenant enumeration:** login (mục 2) và forgot password (`NOT_FOUND`).
4. **Mock token** trong `GrpcJwtGuard` (phụ thuộc port gRPC có lộ ra ngoài không).
5. **Phân quyền gần như không enforce** ở com-bff cho phần lớn route quản trị tenant (mục 1, dòng cuối).

## 8. Không xác minh được

- UI của com-fe (repo không có trong workspace): banner trial/limit, ẩn nút, Owner view-only, validate FE.
- `host-fe` local đang chậm hơn `origin/develop` (chưa pull), nên chưa biết remote `com` đã được mount chưa.
- Phía ACC / HRM khi nhận `tenant.module_granted` (25 danh mục ACC, gán owner vào nhóm Admin ACC).
- Con số chuẩn trong "Login & Password.pdf" / "Thiết lập cài đặt.pdf" mà spec tham chiếu.
- Giá trị env thực tế ở dev/test/uat (`COM_EXCH_RATE_SYNC_ENABLED`, `RESET_PASSWORD_FE_URL`, ...).
