# Luồng đăng nhập CLT Office (login, gọi API, refresh, logout)

> Phân tích ngày 20/10/2026 từ source trên nhánh `develop`: `clt-com` (com-bff, com-service), `clt-common/host-fe`, `clt-accounting/acc-fe`, `clt-accounting/acc-bff`.
> Bản trình chiếu: [login-flow-slides.html](login-flow-slides.html)
>
> Quy ước: **[Sự thật]** là đã đọc thấy trong code. **[Suy luận]** là rút ra từ việc đọc code nhưng chưa chạy thử.

## 0. Tóm tắt

- Người dùng nhập **mã công ty + email hoặc user ID + mật khẩu** trên host-fe. Request đi `POST /api/com/auth/login` → com-bff → gRPC `AuthService.Login` → com-service.
- com-service xác định tenant từ mã công ty, tìm user trong `public.com_usr` (SUPER_ADMIN) hoặc `saas_<co_cd>.com_usr` (tenant), rồi chạy một chuỗi kiểm tra: công ty còn hoạt động, user còn hoạt động, chưa bị khoá, mật khẩu đúng, hồ sơ nhân viên còn hợp lệ.
- Nếu qua hết: ký **access token RS256 sống 5 phút** và **refresh token sống 1 ngày (hoặc 30 ngày khi tick Remember me)**. Refresh token được ghi vào bảng `public.com_auth_tkn`.
- Frontend lưu cả hai token trong **localStorage** và gửi `Authorization: Bearer` cho mọi request. **Không dùng cookie.** Nhiều comment trong code vẫn nói cookie, nhưng đã lỗi thời.
- Refresh token được **xoay vòng** (dùng một lần). Có cửa sổ "phát lại" 30 giây cho trường hợp response bị mất giữa đường.
- Có 4 vấn đề đáng chú ý nhất:
  - Logout phía server thực tế không chạy.
  - host-fe refresh khoảng mỗi 10 giây.
  - acc-bff chấp nhận cả refresh token và token đã logout.
  - com-service chấp nhận token giả `mock-jwt-token-for-*`.

  Xem mục 10.

## 1. Thành phần tham gia

| Thành phần | Vai trò trong luồng login | File chính |
|---|---|---|
| host-fe | Trang login, lưu token, hẹn giờ refresh, logout | `clt-common/host-fe/src/features/login/index.tsx`, `services/api/auth.ts`, `lib/auth-refresh.ts`, `lib/token-refresh-scheduler.ts`, `lib/http.ts` |
| acc-fe | Remote trong module federation, dùng chung token qua localStorage; có bản login riêng khi chạy độc lập | `clt-accounting/acc-fe/src/lib/http.ts`, `lib/auth-refresh.ts`, `remote/RemoteSessionBridge.tsx` |
| com-bff | REST `/api/com/auth/*`, chuyển sang gRPC, kiểm token cho mọi request khác | `src/presentations/auths/auths.controller.ts`, `auths.service.ts`, `common/guards/auth.guard.ts` |
| com-service | Kiểm tra thông tin đăng nhập, ký JWT, lưu và xoay refresh token | `src/module/auths/auth.service.ts`, `token-store.service.ts`, `middlewares/tenant/tenant-schema.interceptor.ts` |
| PostgreSQL | `public.com_co`, `public.com_usr`, `saas_*.com_usr`, `saas_*.com_emp`, `public.com_auth_tkn` | — |
| acc-bff | Tự verify JWT bằng public key, không gọi com-service | `clt-accounting/acc-bff/src/auth/jwt-auth.service.ts`, `rest-auth.guard.ts` |

## 2. Sơ đồ tổng thể của lần đăng nhập

```
host-fe                 com-bff (:9091)              com-service (:50051)                    PostgreSQL
  │ POST /api/com/auth/login                              │                                       │
  │ {usrEml,usrPwd,coCd,loginByUserId,rememberMe}         │                                       │
  ├────────────────────────►│ @Public → bỏ qua AuthGuard  │                                       │
  │                         │ metadata: usrCoCd, loginByUserId                                    │
  │                         ├──── gRPC AuthService.Login ─►│ TenantSchemaInterceptor               │
  │                         │                              │  co_cd → schema (public | saas_x)     │
  │                         │                              │ ValidationPipe(LoginRequestDTO)       │
  │                         │                              │ AuthService.login():                  │
  │                         │                              │  ① công ty ─────────────────────────►│ public.com_co
  │                         │                              │  ② user ────────────────────────────►│ {schema}.com_usr
  │                         │                              │  ③ trạng thái, khoá, bcrypt           │
  │                         │                              │  ④ hồ sơ nhân viên ─────────────────►│ {schema}.com_emp
  │                         │                              │  ⑤ ký access 5m + refresh 1d/30d      │
  │                         │                              │  ⑥ lưu refresh ─────────────────────►│ public.com_auth_tkn
  │                         │◄──── LoginResponse ──────────┤                                       │
  │◄──── 200 JSON ──────────┤                              │                                       │
  │ localStorage: clt-office.access-token / refresh-token                                         │
  │ startRefreshSchedule() → navigate('/') → GET /menus/my-menu → vào trang đầu tiên              │
```

## 3. Từng bước chi tiết

### 3.1 Frontend: trang login (host-fe)

- **Trường nhập** (`features/login/index.tsx`):
  - Mã công ty, tự đổi sang chữ hoa. Phía client không bắt buộc trường này.
  - "UserID / Email", bắt buộc.
  - Mật khẩu, bắt buộc.
  - Ô Remember me.
  - Ngôn ngữ chọn ở `AuthShell`.
  - Có nút passkey nhưng chưa làm gì. **[Sự thật]**
- **Đăng nhập bằng user ID hay email:** `loginByUserId = !email.includes('@')`. Ô nhập không có `@` thì tính là user ID. **[Sự thật]**
- **Body gửi đi** (`services/api/auth.ts`):
  ```json
  { "usrEml": "...", "usrPwd": "...", "coCd": "ABC", "loginByUserId": false, "rememberMe": true }
  ```
  Khi đăng nhập bằng user ID, giá trị user ID vẫn nằm trong trường `usrEml`.
- **Header:** `Accept-Language` là `i18n.language`. Header `Authorization` chỉ được thêm nếu đang có token.
- **Xử lý lỗi:** host-fe đọc `data.error` trong body, không dựa vào HTTP status.
  - `USER_BLOCKED`, `USER_INACTIVE`, `TENANT_INACTIVE` hiện modal.
  - `INVALID_CREDENTIALS` tô đỏ cả 3 ô.
  - Các lỗi khác hiện thông báo lỗi hệ thống.

### 3.2 com-bff: `AuthsController.login`

- Route có `@Public()`, nên `AuthGuard` và `PermissionGuard` bỏ qua.
- `coCd` và `loginByUserId` **không nằm trong message proto `LoginRequest`**. BFF gửi chúng qua gRPC metadata:
  - `usrCoCd = coCd` (grpc-js tự đổi tên key sang chữ thường: `usrcocd`)
  - `loginByUserId = 'true'`
- BFF không bọc try/catch, nên lỗi gRPC đi thẳng tới `GrpcExceptionFilter` (global). Filter này đổi mã gRPC ra HTTP và parse `details` dạng JSON thành `{statusCode, error, message, domain, dataError}`.
- `main.ts` của BFF **không có `ValidationPipe` global**, nên các decorator `class-validator` trên `LoginInputRecipeDto` không được áp dụng. Việc kiểm dữ liệu thật sự diễn ra ở com-service. **[Sự thật]**

### 3.3 com-service: `TenantSchemaInterceptor` (chạy trước mọi handler gRPC)

1. Đọc `authorization`. Lúc login chưa có token, nên không có thông tin user.
2. Xác định `usrCoCd` theo thứ tự:
   - metadata `usrcocd`
   - claim `usrCoCd` trong JWT
   - nếu vẫn không có: lấy domain sau `@` của `usrEml` rồi tra `public.com_co.co_dmn`
3. Đọc cờ `loginbyuserid` và IP gốc của client (`x-client-ip` hoặc `x-forwarded-for`).
4. `getSchemaByUsrCoCd(usrCoCd)`:
   - Ký tự lạ bị loại bỏ.
   - `SUPER_ADMIN` → schema `public`
   - Tenant khác → `saas_<co_cd viết thường>`
   - Mã rỗng → `public`
5. Lưu toàn bộ vào `UserContextStorage` (AsyncLocalStorage) để service đọc lại.

Sau đó `ValidationPipe({ whitelist: true })` kiểm `LoginRequestDTO`: `usrEml` và `usrPwd` bắt buộc và được trim; `rememberMe` là boolean, không bắt buộc. Các field khác bị loại bỏ.

### 3.4 com-service: `AuthService.login()` theo đúng thứ tự trong code

| # | Kiểm tra | Nguồn dữ liệu | Khi không đạt |
|---|---|---|---|
| 1 | Công ty tồn tại (`coCd ILIKE`) | `public.com_co` | `INVALID_CREDENTIALS` (cố ý giống sai mật khẩu, để không lộ mã công ty nào tồn tại) |
| 2 | Công ty đang hoạt động (`use_flg`) | `public.com_co` | `TENANT_INACTIVE` |
| 3 | Tìm user: theo `usr_nm` nếu đăng nhập bằng user ID, theo `usr_eml` nếu bằng email | `public.com_usr` hoặc `saas_x.com_usr` | `INVALID_CREDENTIALS` |
| 4 | Chỉ khi schema là `public`: công ty của user phải khớp mã đã nhập | `com_usr.usr_co_cd` | `INVALID_CREDENTIALS` |
| 5 | User chưa bị admin vô hiệu (`usr_sts`) | `com_usr` | `USER_INACTIVE` |
| 6 | User chưa bị khoá (`is_locked`). Kiểm tra trước bcrypt, nên tài khoản bị khoá không tốn công so mật khẩu | `com_usr` | `USER_BLOCKED` |
| 7 | Lấy danh sách role (chỉ với tenant) | `saas_x.com_usr_role` + `com_role` | — |
| 8 | `bcrypt.compare(usrPwd, usr_pwd)` | — | Tăng bộ đếm lỗi. Đủ 5 lần thì khoá → `USER_BLOCKED`, chưa đủ → `INVALID_CREDENTIALS` |
| 9 | Hồ sơ nhân viên: `sts_cd='I'`, `bklst_flg='Y'` hoặc `rsgnt_dt` ≤ hôm nay | `saas_x.com_emp` (bỏ qua nếu bảng không tồn tại) | `USER_BLOCKED` |
| 10 | Xoá bộ đếm lỗi, cập nhật `last_login_dt` | `com_auth_tkn`, `com_usr` | lỗi chỉ ghi log |
| 11 | Chọn ngôn ngữ: `def_lng` của user → `def_lng` của công ty (nếu ngôn ngữ đó còn bật) → ngôn ngữ mặc định hệ thống → `'en'` | `com_usr`, `com_co`, `com_lng` | — |
| 12 | `scope = SUPER_ADMIN` nếu mã công ty là `super_admin`, ngược lại là `TENANT` | — | — |
| 13 | Ký access token và refresh token, lưu refresh token | `com_auth_tkn` (loại `REFRESH`) | — |
| 14 | Đọc cờ bắt đổi mật khẩu | `com_auth_tkn` (loại `MUST_CHG_PWD`) | lỗi thì coi như `false` |

**Bộ đếm sai mật khẩu:**
- Key là `CO_CD:email-hoặc-usrId` của chính tài khoản. Đăng nhập bằng email hay bằng user ID đều dùng chung một bộ đếm.
- Cửa sổ cố định 15 phút, tính từ lần sai đầu tiên, không trượt theo lần sai sau.
- Ngưỡng là 5 lần. Đủ ngưỡng thì set `is_locked = true` ở schema tenant, đồng thời ở `public.com_usr`.
- Bộ đếm bị xoá ngay sau khi khoá, nên khi admin mở khoá thì user có lại đủ 5 lần thử.
- Mở khoá bằng admin, hoặc bằng cách tự đặt lại mật khẩu (reset password cũng set `is_locked = false`).
- Nếu token store lỗi thì bỏ qua bộ đếm (fail open), vẫn trả `INVALID_CREDENTIALS`.

**Response:**
```
{ success, usr (đã loại usrPwd), token, refreshToken, roles, allowedUrls, lang, mustChangePwd }
```

### 3.5 Frontend sau khi login thành công

- `setAuthTokens` ghi localStorage `clt-office.access-token` và `clt-office.refresh-token`.
- Profile lưu bằng zustand persist, key `clt-office.user-profile`: `{id, name, email, usrCoCd, scope, roles, mustChangePwd}`. acc-fe dùng key riêng `acc-fe.user-profile`.
- Remember me lưu `clt-office.login.rememberMe`, `.login.email`, `.login.companyCode` để điền sẵn form lần sau.
- `startRefreshSchedule(token)` hẹn giờ refresh và ghi `clt-office.token-expires-at` để các tab dùng chung.
- Ngôn ngữ: lấy `lang` trả về, nếu không có thì lấy `usr.usrCo.defLng`, trừ khi user đã chọn ngôn ngữ ở trang login.
- `navigate('/')` → `DefaultLanding` → `GET /api/com/menus/my-menu` → chuyển tới URL đầu tiên được phép vào. Platform operator vào trang quản trị riêng.
- Nếu `mustChangePwd = true` thì hiện `ForceChangePasswordModal`.

## 4. Nội dung token

| | Access token | Refresh token |
|---|---|---|
| Thuật toán | RS256. Ký bằng `JWT_PRIVATE_KEY`, chỉ com-service có | RS256, cùng cặp khoá |
| Thời hạn | **5 phút** (`auth.module.ts`, `expiresIn: '5m'`) | 1 ngày, hoặc 30 ngày khi `rememberMe` |
| Payload | `usrId, usrNm, usrEml, usrCoCd, scope, coNm, roles, allowedUrls, jti, type:'access'` | `usrId, usrCoCd, scope, jti, type:'refresh'` |
| Lưu phía server | Không lưu. Chỉ blacklist `jti` khi logout | Một dòng `REFRESH` trong `com_auth_tkn`, key là `jti` |
| Lưu phía client | localStorage `clt-office.access-token` | localStorage `clt-office.refresh-token` |

`roles` và `allowedUrls` trong JWT **không có giá trị thực tế**: `getAllowedUrlsForUser` đang viết cứng. Quyền thật được kiểm qua `PermissionService.checkUserPermission`. **[Sự thật]**

## 5. Token store: bảng `public.com_auth_tkn`

com-service không dùng Redis. Mọi trạng thái phiên nằm trong một bảng Postgres, khoá chính `(tkn_tp, tkn_key)`, có cột `exp_dt`. Cron chạy mỗi giờ xoá các dòng đã hết hạn.

| `tkn_tp` | Key | Thời hạn | Dùng để |
|---|---|---|---|
| `REFRESH` | jti của refresh token | 1d / 30d (còn lại bao nhiêu thì giữ bấy nhiêu khi xoay) | Refresh token còn sống |
| `REFRESH_USED` | jti cũ | 30 giây | Ghi nhớ cặp token vừa phát khi xoay, để phát lại nếu client không nhận được |
| `BLACKLIST` | jti của access token | đến lúc token hết hạn | Access token đã logout |
| `LOGIN_FAIL` | `CO_CD:email` | 15 phút | Đếm số lần sai mật khẩu |
| `RESET_PWD` | token ngẫu nhiên 32 byte | 15 phút (quên mật khẩu) hoặc 24 giờ (link đặt mật khẩu) | Link đặt lại mật khẩu |
| `MUST_CHG_PWD` | usrId | không hết hạn | Bắt đổi mật khẩu |
| `DEACTIVATED`, `PWD_CHANGED` | usrId | 6 phút (dài hơn 5 phút của access token) | Token phát hành trước mốc này bị từ chối (`getTokensNotBefore`) |

## 6. Các request sau khi đăng nhập

```
acc-fe ──Bearer, x-menu-url, x-session-*──► com-bff
   RequestContextMiddleware + HttpContextInterceptor: lưu token, IP, ngôn ngữ (AsyncLocalStorage)
   AuthGuard ── gRPC VerifyToken ──► com-service (kiểm chữ ký, type, blacklist, notBefore)
   PermissionGuard ── gRPC CheckUserPermission ──► com-service   (SUPER_ADMIN bỏ qua)
   Controller ── gRPC nghiệp vụ + metadata authorization ──► com-service
        TenantSchemaInterceptor (kiểm chữ ký, type, blacklist) → [GrpcJwtGuard nếu controller có dùng] → handler
```

Mỗi request REST tới com-bff tốn ít nhất 2 lời gọi gRPC trước khi vào handler (VerifyToken, rồi CheckUserPermission nếu route có luật), cộng thêm vài truy vấn `com_auth_tkn`.

**Ai kiểm gì với access token** **[Sự thật]**, riêng cột acc-bff theo báo cáo dò code của agent:

| Nơi kiểm | Chữ ký RS256 | `type === 'access'` | Blacklist (logout) | notBefore (đổi mật khẩu, vô hiệu hoá) |
|---|---|---|---|---|
| com-service `AuthService.verifyToken` (AuthGuard của com-bff gọi tới) | ✅ | ✅ | ✅ | ✅ |
| com-service `GrpcJwtGuard` | ✅ | ✅ | ✅ | ✅ (nhưng chấp nhận token giả `mock-jwt-token-for-*`) |
| com-service `TenantSchemaInterceptor` | ✅ | ✅ | ✅ | ❌ |
| acc-bff `JwtAuthService` | ✅ | ❌ | ❌ | ❌ |

## 7. Refresh token

### Phía frontend
- **Ba nguồn kích hoạt:**
  1. Hẹn giờ: host-fe chạy ở `exp − 5 phút`, tối thiểu 10 giây. Khi tab hiện lại (`visibilitychange`) thì kiểm tra lại. Lỗi tạm thời thì thử lại sau 60 giây. acc-fe hẹn ở 25% vòng đời token, tối đa 5 phút.
  2. Gặp 401 thì refresh rồi gửi lại request một lần.
  3. Lúc mở app, `useSessionStatus` refresh im lặng một lần.
- **Chống refresh trùng:**
  - Trong một tab: chỉ có một promise đang chạy, mọi chỗ cần refresh dùng chung.
  - Giữa các tab: Web Lock `clt-office.auth-refresh`.
  - Tab nào thấy `clt-office.token-expires-at` còn mới thì bỏ qua.
- **Thất bại:** `success:false` hoặc 401 thì xoá token và chuyển về `/login?redirect=…`. Tham số `redirect` hiện không được đọc; sau login luôn về `/`.

### Phía com-service (`AuthService.refreshToken`)
1. Verify chữ ký và hạn. Lỗi thì trả `INVALID_REFRESH_TOKEN` với mã gRPC `UNAUTHENTICATED`, BFF đổi thành **401**.
2. `type` phải là `'refresh'`.
3. `consumeRefreshToken(jti)`: `DELETE … RETURNING` trong một câu lệnh, nên mỗi token chỉ dùng được một lần, kể cả khi có hai request chạy song song.
4. Không thấy dòng → `replayRotation`:
   - Nếu trong 30 giây trước token này đã được xoay, và token thay thế chưa được dùng, thì trả lại **đúng cặp đã phát**. Đây là cách xử lý BUG519: response bị mất giữa đường thì phiên vẫn còn.
   - Ngược lại → 401.
5. Kiểm lại trong DB user còn hoạt động và chưa bị khoá. Lỗi DB thì từ chối (fail closed).
6. Kiểm `notBefore`: user đổi mật khẩu hoặc bị vô hiệu sau khi refresh token được phát thì từ chối.
7. Phát access token mới và refresh token mới. **Thời hạn còn lại của refresh token được giữ nguyên, không gia hạn**: phiên Remember me vẫn kết thúc đúng 30 ngày sau lần login.
8. `saveRotatedPair` vào `REFRESH_USED` (30 giây). Lỗi thì chỉ ghi log.

## 8. Logout

**Thiết kế:**
- `POST /api/com/auth/logout` không có `@Public`, nên cần access token hợp lệ.
- com-service blacklist `jti` của access token tới lúc hết hạn và xoá dòng `REFRESH`.
- Nếu không ghi được vào token store thì trả lỗi, không báo thành công giả.

**Thực tế** **[Sự thật]**: `logout()` của host-fe và acc-fe gọi `clearAuthTokens()` **trước** khi gửi request:
```ts
const refreshTokenValue = getRefreshToken();
clearAuthTokens();                                   // xoá token trong localStorage
await http.post(`${GATEWAY.com}/auth/logout`, {...}); // interceptor không còn token để gắn Bearer
```
- Request đi mà không có `Authorization`, nên `AuthGuard` trả 401 và com-service **không thu hồi gì cả**. Lỗi bị `catch {}` nuốt mất.
- Hệ quả:
  - Refresh token vẫn sống tới 1–30 ngày trong `com_auth_tkn`.
  - Access token vẫn dùng được tới 5 phút.
  - Ai đã lấy được refresh token (ví dụ qua XSS, vì token nằm trong localStorage) vẫn tiếp tục dùng được sau khi người dùng đã logout.
- **Cách sửa gợi ý:** gửi request logout trước rồi mới xoá token. Hoặc đánh dấu route logout `@Public()` để nó tự thu hồi dựa trên refresh token trong body.

Phía client, host-fe còn gọi `clearSession()`, `resetTabs()`, `navigate('/login')`. acc-fe làm thêm `markLoggedOut()` (chặn refresh sau đó) và `queryClient.clear()`; host-fe không có hai bước này.

## 9. Quên và đặt lại mật khẩu

1. `/forgot-password`: nhập mã công ty và email → `POST /auth/forgot-password`.
   - Không tìm thấy công ty hoặc email thì trả `success:false, type:'NOT_FOUND'`, cùng một kiểu cho cả hai trường hợp để không lộ thông tin.
2. Tìm thấy:
   - Tạo token ngẫu nhiên, lưu `RESET_PWD` 15 phút.
   - Link có dạng `${RESET_PASSWORD_FE_URL}/reset-password?token=…`.
   - Ghi outbox `user.forgot_password` vào `{schema}.com_evnt_otbx`. Cron đẩy lên Kafka `…com.user`, ntfc-service gửi mail theo template `COM_USER_FORGOT_PASSWORD`.
3. `/reset-password?token=`: `GET /auth/verify-reset-token` để điền sẵn email.
4. `POST /auth/reset-password`:
   - Kiểm token (chỉ xem, chưa xoá), chính sách mật khẩu, và không được trùng mật khẩu cũ.
   - Cập nhật `usr_pwd` (bcrypt) và mở khoá tài khoản.
   - Sau đó mới xoá token, xoá cờ `MUST_CHG_PWD`, và `revokeUserSessions`: ghi `PWD_CHANGED` và xoá mọi refresh token của user.
   - Lỗi trả về theo `type`: `TOKEN_INVALID`, `PASSWORD_POLICY`, `PASSWORD_REUSED`.

## 10. Phát hiện và rủi ro

| Mức | Vấn đề | Bằng chứng | Hệ quả |
|---|---|---|---|
| 🔴 Cao | **Logout phía server không chạy** | host-fe `services/api/auth.ts` và acc-fe `services/api/auth.ts`: `clearAuthTokens()` chạy trước `http.post('/auth/logout')`. Route logout không `@Public` | Refresh token không bị thu hồi, sống tới 30 ngày sau khi user bấm logout |
| 🔴 Cao | **acc-bff không kiểm `type`, blacklist và notBefore** | `acc-bff/src/auth/jwt-auth.service.ts` chỉ `jwt.verify` (theo báo cáo agent) | Refresh token (sống 1–30 ngày) dùng được như access token với mọi API kế toán. Token đã logout, hoặc của user đã đổi mật khẩu, vẫn dùng được |
| 🔴 Cao | **Token giả trong `GrpcJwtGuard`** | `grpc-jwt.guard.ts`: `Bearer mock-jwt-token-for-<id>` được chấp nhận, tenant cứng là `team_sale` | Ai gọi thẳng được gRPC của com-service thì vượt qua guard. Đi qua com-bff thì bị chặn, vì AuthGuard verify trước |
| 🟠 Trung bình | **host-fe refresh khoảng mỗi 10 giây** | `token-refresh-scheduler.ts`: buffer 5 phút, comment ghi "com-service's 30m token", trong khi `auth.module.ts` ký `5m` → `max(exp − 5m − now, 10s)` luôn ra 10 giây | Mỗi tab đang mở gọi refresh mỗi 10 giây. Mỗi lần là một lượt xoay token, vài lệnh ghi `com_auth_tkn` và một truy vấn DB kiểm user |
| 🟠 Trung bình | **Sai mật khẩu nhiều khả năng trả HTTP 500** **[Suy luận]** | `throwLoginError` ném `RpcException(string)` không có `code` → Nest gửi object không có `code` → grpc-js đặt `UNKNOWN (2)` → `GrpcExceptionFilter` đổi `2 → 500` | FE vẫn chạy đúng vì đọc `data.error`. Nhưng log, giám sát và cảnh báo sẽ thấy lỗi 500 mỗi lần user gõ sai mật khẩu |
| 🟠 Trung bình | Ai biết email và mã công ty đều có thể khoá tài khoản người khác | 5 lần sai trong 15 phút thì khoá, cần admin hoặc reset mật khẩu để mở | Tấn công khoá tài khoản (DoS) nhằm vào từng user |
| 🟠 Trung bình | Kiểm tra session identity (409) chưa được nối vào | `session-identity.ts` trong com-bff và acc-bff chỉ có file test dùng | acc-fe có xử lý 409 nhưng không bao giờ nhận được. Khi hai tab đăng nhập hai user khác nhau thì không có lớp chặn này |
| 🟢 Thấp | `TenantSchemaInterceptor` không kiểm notBefore | Khác `verifyToken` và `GrpcJwtGuard` | Trong khoảng 5 phút sau khi đổi mật khẩu, lời gọi gRPC trực tiếp có thể vẫn chạy với ngữ cảnh cũ |
| 🟢 Thấp | `roles` và `allowedUrls` trong JWT vô nghĩa | `getAllowedUrlsForUser` viết cứng; `usrRole` là mảng JSON nên `roles = [[…]]` | Đừng dựa vào hai claim này để phân quyền |
| 🟢 Thấp | `last_login_dt` bị cập nhật 3 lần mỗi lần login | `login()` tự update, rồi gọi `touchLastLogin()` update lại | Thừa 2–4 câu UPDATE |
| 🟢 Thấp | Tham số `?redirect=` không được dùng | `resolveRedirectTarget` không ai gọi; login luôn `navigate('/')` | Hết phiên giữa chừng thì sau khi đăng nhập lại về trang đầu, không về trang đang làm |
| 🟢 Thấp | Comment lỗi thời nói về cookie | `auth.ts` "clears both auth cookies", `token-refresh-scheduler.ts` "cookie pair" | Dễ hiểu sai cơ chế |
| 🟢 Thấp | `coCd ILIKE` không escape `_` và `%` | `companyRepository.findOne({ coCd: ILike(coCd) })` | `_` khớp một ký tự bất kỳ; mã công ty có `_` có thể khớp nhầm |

## 11. Bảng tham số thời gian

| Tham số | Giá trị | Nơi khai báo |
|---|---|---|
| Access token | 5 phút | `com-service/src/module/auths/auth.module.ts` |
| Refresh token | 1 ngày, hoặc 30 ngày khi Remember me | `auth.service.ts` `REFRESH_TOKEN_TTL_*` |
| Cửa sổ phát lại khi xoay token | 30 giây | `token-store.service.ts` `ROTATION_REPLAY_TTL_SECONDS` |
| Khoá do sai mật khẩu | 5 lần trong 15 phút (cửa sổ cố định) | `auth.service.ts` `MAX_FAILED_LOGIN_ATTEMPTS`, `LOGIN_FAIL_WINDOW_SECONDS` |
| Link quên mật khẩu | 15 phút | `password-link.service.ts` |
| Link đặt mật khẩu (tạo user, admin reset) | 24 giờ | `password-link.service.ts` |
| Mốc DEACTIVATED / PWD_CHANGED | 6 phút | `token-store.service.ts` |
| Dọn `com_auth_tkn` | mỗi giờ | `token-store.service.ts` `@Cron` |
| Hẹn giờ refresh của host-fe | `exp − 5 phút`, tối thiểu 10 giây, thử lại sau 60 giây | `host-fe/src/lib/token-refresh-scheduler.ts` |
| Hẹn giờ refresh của acc-fe | 25% vòng đời token, tối đa 5 phút | `acc-fe/src/lib/token-refresh-scheduler.ts` |

## 12. Đọc code theo thứ tự này

1. `clt-common/host-fe/src/features/login/index.tsx` → `services/api/auth.ts`
2. `clt-com/com-bff/src/presentations/auths/auths.controller.ts` → `auths.service.ts`
3. `clt-com/com-service/src/middlewares/tenant/tenant-schema.interceptor.ts`
4. `clt-com/com-service/src/module/auths/auth.service.ts` (`login` dòng 209, `refreshToken` dòng 507, `logout` dòng 644, `verifyToken` dòng 682)
5. `clt-com/com-service/src/module/auths/token-store.service.ts`
6. `clt-com/com-bff/src/common/guards/auth.guard.ts` và `infrastructure/filters/grpc-exception.filter.ts`
7. `clt-common/host-fe/src/lib/auth-refresh.ts` và `token-refresh-scheduler.ts`
