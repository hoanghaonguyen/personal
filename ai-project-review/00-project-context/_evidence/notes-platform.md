# Audit mảng PLATFORM DÙNG CHUNG (chỉ đọc)

Gốc workspace: `d:\HoangHao\CLV\SAAS_Internal\`. Ngày audit: 2026-11-28.
Quy ước: **[ĐX]** = Đã xác minh (có bằng chứng file:dòng hoặc lệnh git); **[GĐ]** = Giả định / suy luận.
Không đọc nội dung các file `env/.env.*` (bị chặn bởi permission; chỉ biết chúng được track trong git). Đã mask token trong mọi chỗ nhắc `.npmrc`.

---------------------------------------------------------------------------
## 0. TỔNG QUAN & QUAN HỆ GIỮA CÁC REPO

### 0.1 Bản đồ vai trò [ĐX]
| Repo | Vai trò thật | Loại |
|---|---|---|
| `saas-protobuf` | Hợp đồng gRPC của các mảng **MRP / WMS / MES / LGS(logistics) / payment(mẫu)** + helper Redis pub/sub. Publish npm `@clv-factory-saas/saas-protobuf` và Maven `clv-factory-saas:saas-protobuf` (Java) | Thư viện |
| `COM/factory-com-protobuf` | Hợp đồng gRPC riêng của module **COM** (auth, user, company, menu, role, button, language, common code, country, permission...). Publish npm `@clv-factory-com/factory-com-protobuf` | Thư viện |
| `saas-common-ui` | Thư viện React component `@clt-saas-ui/saas-common-ui` (+ Tailwind preset), kiêm site demo Next.js | Thư viện |
| `COM/factory-com-backend-service` | Service NestJS gRPC (không có HTTP): auth/JWT, user, company (kiêm provisioning tenant DB), menu/role/button authority, language, mã chung, upload file, API monitor, saga log | Backend |
| `COM/factory-com-bff` | BFF NestJS + GraphQL (Apollo) cho COM; gọi gRPC sang COM backend; AuthGuard + PermissionGuard | BFF |
| `COM/factory-com-frontend` | Next.js "COM Admin console" (quản trị company, user, role, menu, button, authority). Đăng nhập thực tế qua portal | FE |
| `saas-portal` | **Portal FE hiện hành**: trang login + launcher chọn hệ thống (COM/MRP/MES/WMS/LGS/SEOYOUNG/SNY dashboard) + profile + đổi ngôn ngữ | FE |
| `portal-frontend` | **Phiên bản cũ/song song của saas-portal** (cùng cấu trúc src, Next 13.5.4, common-ui 0.1.6). Xem 0.2 | FE (legacy) |

Luồng chuẩn [ĐX]:
```
Browser ──GraphQL (Apollo)──> factory-com-bff (/graphql, prefix REST = /rest)
                                   │  gRPC (Transport.GRPC, metadata: authorization=Bearer JWT)
                                   ▼
                         factory-com-backend-service (gRPC :PORT||50051)
                                   │ TypeORM/pg + raw SQL
                                   ▼
                  PostgreSQL: DB chính (public: com_co, com_mnu, com_usr của CLV/CLT...)
                           + DB tenant `saas_<coCd>` (schema = lower(coCd))
```
- Portal/COM-FE/các FE module (MRP/MES/WMS/LGS/SY) chia sẻ cookie `token` + `hcUserData` qua domain gốc (`NEXT_PUBLIC_ROOT_DOMAIN`) → SSO kiểu "shared cookie" (saas-portal/src/app/login/page.tsx:262-291; COM FE middleware chuyển hướng về `${NEXT_PUBLIC_PORTAL_URL}/login` khi thiếu cookie — COM/factory-com-frontend/src/middleware.ts:14-16).
- Các BFF của module khác (saas-bff, saas-mrp-bff, saas-wms-bff, SEOYOUNG/saas-sy-bff) phụ thuộc cả hai package protobuf (xem 0.3) → COM backend là nơi cấp/verify JWT cho toàn nền tảng [GĐ: các BFF module gọi COM gRPC để verify token — chưa kiểm vì ngoài phạm vi, nhưng phụ thuộc `factory-com-protobuf` 0.8.72 của chúng cho thấy hướng này].

### 0.2 saas-portal vs portal-frontend [ĐX]
- Cùng cây `src/` (apollo, app/(dashboard), app/login, app/logout, contexts, graphql, i18n, presentation, types); `diff -rq` chỉ khác biến env, tên query, middleware.
- Remote git khác: `portal-frontend` → `http://gitlab.cyberlogitec.com.vn/saas/portal-frontend.git`; `saas-portal` → `.../clv-factory/saas/saas-portal.git`.
- **CI của saas-portal build/push image tên `saas/portal-frontend`** (saas-portal/deployment/.gitlab-ci-uat.yml: `docker push ${REGISTRY_HOST}/saas/portal-frontend:${IMAGE_TAG}`) ⇒ saas-portal là kế thừa/đang thay thế portal-frontend. [ĐX về tên image; kết luận "kế thừa" là GĐ có cơ sở]
- portal-frontend: chỉ có `deployment/.gitlab-ci-dev.yml` (không có uat/sy-uat), Next 13.5.4 / React 18.2 / common-ui 0.1.6; `src/middleware.ts` **bị comment toàn bộ**; dùng biến cũ `NEXT_PUBLIC_DASHBOARD_URL_FE`, `NEXT_PUBLIC_FAC_ROOT_DOMAIN`; query menu còn truyền `getApplicationMenuByCompanyCodeInput {coCd}` (API BFF kiểu cũ) trong khi saas-portal gọi không tham số (lấy từ JWT).
- Commit gần nhất: portal-frontend 2026-03-16; saas-portal 2026-05-13 (local còn thiếu 2 commit "Upload File / Update Library" 2026-05-15 trên origin/develop).
- Kết luận: **portal-frontend = legacy/dead-ish; saas-portal = hiện hành** [ĐX bằng chứng trên; mức độ "đã ngừng deploy" là GĐ].

### 0.3 Ai tiêu thụ package chung [ĐX — đọc package.json các repo, bỏ Accounting/clt-com/infoplus]
| Package | Phiên bản đang pin ở consumer |
|---|---|
| `@clv-factory-saas/saas-protobuf` | saas-bff 0.1.78, saas-wms-bff 0.1.78, saas-wms-service 0.1.78, saas-mes-domain 0.1.77, saas-mrp-bff 0.1.77, saas-mrp-service 0.1.77, saas-lgs-service 0.1.67; (cũ: draft/saas-mrp-bff 0.1.53, MRP-old 0.1.25, WMS-old 0.1.24) |
| `@clv-factory-com/factory-com-protobuf` | COM backend & COM BFF 0.8.73; saas-bff / saas-mrp-bff / saas-wms-bff 0.8.72; SEOYOUNG sy-api & sy-bff 0.8.64 |
| `@clt-saas-ui/saas-common-ui` | COM-FE, saas-lgs-fe, saas-mes-fe, saas-mrp-fe, saas-wms-fe = 0.1.38; saas-portal 0.1.36; SEOYOUNG sy-fe 0.1.34; draft mrp-fe 0.1.37; portal-frontend 0.1.6; WMS-old 0.1.20 |

⇒ **Drift phiên bản lớn**: các module chạy trên nhiều bản khác nhau của hợp đồng/UI (ví dụ SEOYOUNG ở 0.8.64 vs COM service 0.8.73).

### 0.4 CẢNH BÁO: bản local lệch origin [ĐX bằng `git rev-list`]
| Repo | Local HEAD vs `origin/<branch>` (theo lần fetch cuối) |
|---|---|
| saas-common-ui | **78 commit sau origin/develop** (local `package.json` v0.1.13, CHANGELOG dừng 0.1.13; origin/develop = 0.1.38, Next 16.2.3, React 19). Nội dung mục 2 mô tả **working tree local (stale)**, có bổ sung điểm khác của origin |
| COM/factory-com-protobuf | **23 commit sau origin/develop** (local 0.8.54; origin/develop 0.8.66; consumer pin 0.8.73 → còn thiếu thêm ít nhất 7 bản). Local thiếu proto `adm/system_configuration`, `commonapi`, `tradepartner`, `languagemanagement`, `upload_file`, `common_saga` mà backend đang import |
| saas-portal | 2 commit sau origin/develop |
| saas-protobuf | đang ở nhánh `feature/SAAS-sync-data-WMS-to-MES`, bằng origin/develop (0.1.77), nhưng consumer đã dùng 0.1.78 → còn bản mới hơn chưa fetch |
| còn lại | khớp origin |
Hệ quả: không thể tái hiện đầy đủ contract COM từ working tree; phải dựa vào bản đã publish trên GitLab registry.

---------------------------------------------------------------------------
## 1. `saas-protobuf`

**1. Mục đích** [ĐX]: repo contract gRPC dùng chung của SaaS (MRP/WMS/MES/LGS), sinh code TS (ts-proto + NestJS) và Java (grpc-java). Người dùng: các BFF/service Node (saas-bff, saas-*-bff, saas-mes-domain, saas-lgs-service, saas-wms-service, saas-mrp-service) — xem 0.3; Java backend MRP (README mục "MRP (Java Backend)"; scripts/manual_update_grpc.sh:2-4 map `mrp → saas-mrp`). Git: 895 commit, 2024-01-29 → 2026-05-25, nhánh hiện tại `feature/SAAS-sync-data-WMS-to-MES`.

**2. Tech stack** [ĐX package.json]: Buf CLI `@bufbuild/buf ^1.32.1` (buf.gen.yaml v1), plugin `stephenh-ts-proto v1.163.0` (opts: nestJs, addGrpcMetadata, outputIndex, useDate), `pseudomuto-doc` → docs/PROTO.md; Java: `protoc 24.4`, `protoc-gen-grpc-java 1.58.0`, Gradle 8.5/JDK 21 (java/build.gradle: protobuf-java 3.24.4, grpc 1.58.0). TS: NestJS 10 microservices, `@grpc/grpc-js ^1.8.20`, ioredis ^5.4.1, TypeScript ^5.1.6, Jest 29, ESLint 8, husky/commitlint/commitizen, **changesets** (`changesets-gitlab`).

**3. Cấu trúc** [ĐX]:
- `src/app/<domain>/...` — 254 file `.proto`, **197 service**, **754 rpc** (đếm bằng grep). Phân bố: `mrp` 109, `mes` 59, `wms` 50, `logistics` 29, `payment` 4, `base` 3.
- Quy ước: `.../base/<entity>/v1/*.proto` (message) + `.../<entity>/service/v1/*.proto` (service). Domain `mrp` chia `adm/ common/ feature_public/ gateway/ mgt/ stk/ ui_report/ bridge/ integration/...`; `wms` chia `adm/ common/ mgt/ mobile/ stk/ supplier/ integration/`.
- `src/index.ts` export `./gRPC/generate` và `./redis`. `src/redis/` (155 dòng): `RedisService` publish/subscribe, hỗ trợ cluster/single qua env `REDIS_MODE`, `REDIS_CLUSTER_HOSTS`, `REDIS_URL`, `ENABLE_REDIS`, `REDIS_CLUSTER_NATMAP` (redis.providers.ts:17-62) — tức là package vừa là contract vừa chứa code runtime.
- `src/app/base/saga/v1/saga_context.proto`: `SagaContext/SagaCompensateContext/SagaResponse` — envelope dùng cho **saga orchestration** ở BFF: forward RPC + compensate RPC, `tx_ref` làm idempotency/handle (file comment: "persist tx_ref into com_saga_step"). Các service `*integration*` (src/app/{wms,mes,mrp,logistics}/integration/v1/*.proto) dùng nó, ví dụ `MesIntegrationCustomerOrderService.CallMesForCustomerOrder/RevertCustomerOrder`, `LgsIntegrationPurchasingOrderService`, `WmsIntegrationAuditInfoService`, `WmsIntegrationReceivingPlanService`, `MrpWmsLookupService`, `MrpOrderProgressService`, `MrpBomDataService`. Bảng lưu saga ở COM backend (`com_saga`, `com_saga_step`; xem mục 4).
- Không có proto COM trong repo này (COM có package riêng).

**4. Auth** [ĐX]: không có logic auth — chỉ contract. (Auth/metadata do từng service xử lý; `addGrpcMetadata=true` để truyền `Metadata`.)

**5. Giao tiếp**: gRPC contract + Redis pub/sub helper (src/redis/redis.service.ts). Không Kafka/RabbitMQ.

**6. DB**: không có.

**7. Tính năng**: xem phân bố ở mục 3. Ví dụ luồng saga đầu-cuối chỉ mô tả ở mức contract; implement nằm ở BFF module (ngoài phạm vi).

**8. Test / CI / Deploy** [ĐX]:
- Test: `test/gRPC/user.service.test.ts` — **1 file duy nhất**, kiểm tra proto `payment/user` (mẫu template cũ, không liên quan MRP/WMS/MES); không có test cho contract thật. Không có job test trong CI.
- `.gitlab-ci.yml`: stage `comment` (MR: `yarn buf:lint` + changesets comment), `release` (develop: `yarn build:prod` + `changesets-gitlab` publish npm vào GitLab project 1129), `maven-publish` (chỉ khi commit message `^Version Packages`: `buf generate --template buf.gen.java.yaml --exclude-path src/app/logistics/import` rồi `gradle publish`). Registry npm/maven là `http://` (không TLS) (package.json publishConfig; java/build.gradle `allowInsecureProtocol = true`).
- `buf.yaml`: `breaking` bỏ qua `FIELD_NO_DELETE, RPC_NO_DELETE, ENUM*_NO_DELETE` (nới lỏng kiểm tra tương thích); lint bỏ `RPC_*_STANDARD_NAME`.
- Không Dockerfile (thư viện).

**9. Rủi ro / dở dang** [ĐX]:
- **Code sinh ra được commit vào git**: `git ls-files src/gRPC` = 946 file → diff rất ồn, dễ conflict; đồng thời `.gitignore` có `/dist`,`/gen`,`java` nhưng 22 file `java/.gradle/**` vẫn đang được track (đang hiện "M/D" trong `git status`).
- File rác `clv-factory-saas-saas-protobuf-0.1.73.tgz`, `0.1.74.tgz` nằm trong thư mục (bị ignore bởi `*.tgz`).
- `logistics/import` bị loại khỏi build Java (CI) → Java chỉ có subset; lý do không rõ [GĐ: protos import chưa tương thích].
- Namespace nhập nhằng `app.mrp.*` hay trùng tên service giữa domain (nhiều `customer_order.proto` ở mes/mrp/logistics) — chưa kiểm xung đột tên TS export.
- README còn nhắc repo cũ `factory-mes-domain`, `factory-bff`, `factory-domain-importing-logistic` (scripts/manual_update_grpc.sh:3) — tài liệu lỗi thời so với tên repo thật (`saas-bff`, `saas-mes-domain`, ...).
- Drift: consumer 0.1.78 > local 0.1.77.

---------------------------------------------------------------------------
## 2. `saas-common-ui`

**1. Mục đích** [ĐX]: thư viện component React dùng chung `@clt-saas-ui/saas-common-ui` (design system CLV: Button, Input, Table, Datepicker, Sidebar/Navbar, Modal, TreeView, Dropdown, Toastify, Tabs, Radio, Checkbox, Breadcrumb, Progress...) + Tailwind preset `./tailwind-preset` (src/clv-preset.ts). Tất cả FE (portal, COM-FE, MRP/MES/WMS/LGS/SY-FE) import. Git: 258 commit, 2024-02-16 → 2026-03-03 (local) / 2026-05-14 (origin).

**2. Tech stack** [ĐX]: build `tsup ^8.5.1` (ESM+CJS+dts; `noExternal: flowbite-react`; png → dataurl) (tsup.config.ts). Local: Next 14.1.0 (chỉ cho demo), React 18, flowbite-react 0.7.2, antd ^6.2.1 (peer), @tanstack/react-table ^8.11.7, @dnd-kit, class-variance-authority, dayjs, lodash(-es), react-icons, tailwind 3.3.5. **origin/develop**: Next 16.2.3, React 19.0.5, thêm `@ant-design/icons`, ESLint flat config. Release: changesets (`.changeset/config.json` có `baseBranch: "main"` nhưng nhánh làm việc là `develop` → [ĐX] cấu hình lệch, tác động chưa rõ).

**3. Cấu trúc** [ĐX]: `src/index.ts` (entry thư viện, danh sách export), `src/clv-preset.ts`, `src/components/*` (~38 thư mục, 17.2k dòng; lớn nhất `TableCLV/TableCustomCLV.tsx` 1520 dòng, `TableNoPgCLV` 652, `CLVCustomTable` 541, `SidebarCLV` 445), `src/hooks` (useDebouncedInput, useMouse, useOutsideClick), `src/app/example/*` (33 trang demo) và `src/app/quick-start` = site catalogue chạy `next dev -p 3333`. Dockerfile chạy `yarn dev` (EXPOSE PORT) — tức container chỉ phục vụ site demo. origin/develop thêm: BadgeCLV, SwitchCLV, DateRangePickerCLV, CodeBlock, ExampleSidebar, theme CSS vars.
- Trùng lặp component: song song `CLVButton` / `ButtonCLV`, `CLVModal` / `ModalCLV`, `CLVDropdown` / `DropdownCLV`, `Sidebar` / `SidebarCLV`, `DatePickerCLV`/`CLVDatepicker`/`DatePickerV2`, `TableCLV`/`CLVCustomTable`/`TableNoPgCLV` (src/index.ts:2-60) → API chồng chéo/legacy.

**4–6.** Không có auth/giao tiếp/DB.

**7. Tính năng**: danh mục component ở mục 3. Không story/test.

**8. Test/CI** [ĐX]: **0 file test/spec/stories**. CI (`.gitlab-ci.yml`): MR → `yarn lint` + `yarn build:prod` + changesets comment; build image `saas/saas-common-ui:develop`; push develop → `changesets-gitlab` publish npm vào GitLab project 1128 (http://, không TLS); deploy container `saas-common-ui-dev`. `Dockerfile` nhận `PAT_TOKEN` qua `--build-arg SAAS_COM_UI_PAT_TOKEN` rồi `ENV` → token lưu trong layer image [ĐX Dockerfile:5-6, CI build-source].

**9. Rủi ro** [ĐX]: working tree local stale 78 commit; version CHANGELOG local 0.1.13 vs consumer 0.1.38; không test/visual regression cho thư viện được 8 FE dùng; `peerDependencies` local `react ^18` nhưng consumer COM-FE/portal đang dùng React 19 (origin đã sửa thành `^18 || ^19`); `flowbite-react <=0.7.2` ép khoá phiên bản cũ; lint trong CI dùng `next lint` (local) deprecated.

---------------------------------------------------------------------------
## 3. `COM/factory-com-protobuf`

**1. Mục đích** [ĐX]: contract gRPC của module COM. Consumer: COM backend + COM BFF (0.8.73), saas-bff/saas-mrp-bff/saas-wms-bff (0.8.72), SEOYOUNG bff/api (0.8.64). Git: 190 commit, 2024-09-04 → 2026-03-05 (local); origin/develop đến 2026-04-12.

**2. Stack** [ĐX]: Buf v2 (`buf.yaml version: v2`, deps googleapis), ts-proto ^2.11.4 (buf.gen.yaml v1: nestJs, addGrpcMetadata, useDate, exportCommonSymbols; `buf.index.gen.yaml` sinh index file), changesets. Publish `@clv-factory-com/...` vào GitLab project 895. Khác saas-protobuf: ts-proto 2.x, buf v2, **không** có Java build ở local (origin có `buf.gen.java.yaml` + `java/`), `exports "./*"` trỏ dist.

**3. Cấu trúc**: `proto/<feature>/v1/*.proto`. Local 15 file; **origin/develop 18 file**: accessrole, accessrolebutton, adm/system_configuration, adminuser, auth, buttonmanagement, commonapi, company, companycode, country, lang, menu, menubutton, pagination, permission, role, tradepartner, userrole. Dịch vụ/rpc chính [ĐX]: `AuthService{Login,Logout,VerifyToken,GetCompanyCodeByUserId,GetUsers,GetUserDetailById}`, `AdminUserService` (14 rpc: user/admin user CRUD, change/reset password, GetMe/UpdateMe), `CompanyManagementService`, `MenuManagementService` (7 rpc), `RoleService` (7 rpc kể cả CopyRole, SaveAuthority), `AccessRoleService`, `AccessRoleButtonService`, `MenuButtonService`, `ButtonManagementService`, `CompanyCodeService`, `PermissionService.CheckUserPermission`, `LanguageService`, `CountryService`, (origin) `CommonApiService`, `SystemConfigurationService`, `TradePartnerService`.
- Backend import thêm các package **không có trong local và không có trong origin đã fetch**: `languagemanagement/v1`, `upload_file/v1`, `commonapi/v1/common_saga.proto` (COM/factory-com-backend-service/src/config/grpc-config.ts:17-20,45-57) ⇒ nằm trong các bản 0.8.67–0.8.73 chưa có local.

**4–6.** N/A.
**8.** Không có test (`ls test` không tồn tại; package.json có script `test` trỏ `./test/jest.json` không tồn tại). CI: MR → changesets comment + `buf lint`; default branch → `yarn gen && yarn build && changesets-gitlab` (publish). Lưu ý CI dùng `YARN_ENABLE_IMMUTABLE_INSTALLS=false`. `node:latest` (không pin version) (.gitlab-ci.yml).
**9.** Dependencies kiểu app nằm trong `dependencies` (`@bufbuild/buf`, `changesets`...), `@nestjs/microservices ^9.4.3` trong khi backend dùng ^10 (peer drift); tgz 0.8.43 trong thư mục; local stale 23 commit; `tradepartner` proto có ở contract nhưng **không** thấy module tương ứng ở COM backend (không có trong grpc-config.ts và `src/module/*`) [ĐX về việc vắng module; ai implement là chưa rõ — có thể ở repo khác].

---------------------------------------------------------------------------
## 4. `COM/factory-com-backend-service`

**1. Mục đích** [ĐX README + code]: "NestJS backend cho dòng sản phẩm COM chạy gRPC microservice (không HTTP)". Là **identity + tenant + menu/role authority service của toàn nền tảng**: login/JWT, user/admin user, company (CLV/CLT quản lý tenant), menu & button authority theo company/role, language, mã chung, upload file, API monitor, saga log. Git: 284 commit, 2024-09-05 → 2026-06-24, nhánh `develop`.

**2. Tech stack** [ĐX package.json]: NestJS ^10 (`@nestjs/common/core ^10`, microservices ^10.4.1, jwt ^10.2, typeorm ^10.0.2, swagger ^11.2.5 [không thấy dùng vì không có HTTP — GĐ]), TypeORM ^0.3.20 + `pg ^8.12` + `typeorm-naming-strategies` (SnakeNamingStrategy) (config/type-orm-config.ts), `@grpc/grpc-js ^1.10`, bcrypt ^5.1.1, class-validator/transformer, Jest 29 + ts-jest, ESLint 9 (flat) + Prettier 3.7, husky, Yarn 1, Node 20 (Dockerfile). Không Redis/Kafka/RabbitMQ.

**3. Cấu trúc & entry** [ĐX]:
- `src/main.ts`: `NestFactory.createMicroservice(AppModule, grpcConfig)` + `TenantSchemaInterceptor` global; cài `pg types.setTypeParser(1114, str+'Z')` để sửa lệch 7h timezone (main.ts:9-12).
- `src/config/grpc-config.ts`: gRPC server `0.0.0.0:${PORT||50051}`, 17 package, load `.proto` từ `node_modules/@clv-factory-com/factory-com-protobuf/proto`.
- `src/module/*` (19 module, mỗi module gồm `grpc-*.controller.ts` + `*.service.ts` + dto): access-menu, access-role-buttons, access-roles, admin-users (1307 dòng service lớn nhất), auths, buttons, common-api, common-saga, companies, company-codes, countries, language, language-management, menu-buttons, menus, roles, system-config, upload-file, shared.
- `src/entities/*` (24 file), `src/database/{migrations,seeders,tenant-datasource.manager.ts,data-source.ts}`, `src/utils/user-context.ts` (AsyncLocalStorage chứa usrId/usrCoCd/currentSchema/loginByUserId), `src/middlewares/{tenant,exceptions}`.

**4. Authentication / Authorization / Multi-tenant** [ĐX]:
- Login: `AuthService.login` (module/auths/auth.service.ts:~55-175): tìm `com_co` theo coCd → tìm user: nếu schema public (CLV/CLT) dùng TypeORM repo `com_usr`; còn lại dùng **raw SQL** trên DataSource tenant `FROM ${schema}.com_usr` → `bcrypt.compare` → ký JWT.
- JWT: **RS256**, key từ env `JWT_PRIVATE_KEY/JWT_PUBLIC_KEY`, **expiresIn: '300d'** (module/auths/auth.module.ts:18). Payload: usrId, usrNm, usrEml, roles, allowedUrls, usrCoCd, coNm. Không refresh token, không revoke; `Logout` rpc **ném `Error('Method not implemented.')`** (grpc-auth.controller.ts:53); `getUserDetailById` cũng chưa implement (:34).
- Tenant routing: `TenantSchemaInterceptor` (middlewares/tenant/tenant-schema.interceptor.ts) đọc metadata `authorization` → verify JWT bằng public key; xác định `usrCoCd` theo thứ tự **metadata `usrcocd` → JWT coCd → tra `com_co.co_dmn` theo domain email** (:59-72); `getSchemaByUsrCoCd` (module/shared/helper.ts): CLV/CLT → `public`; `SY` → `iz_main`; còn lại `lower(coCd)`; chuỗi được sanitize `[^a-zA-Z0-9_]`.
- Mô hình **database-per-tenant**: `TenantDataSourceManager.resolveBySchema` → `saas_<schema>` (cache DataSource theo tên DB; SEOYOUNG ánh xạ `iz_main/iz_erp → saas_sy`) (database/tenant-datasource.manager.ts:14-48). DB chính chứa bảng `public.*` (com_co, com_mnu, com_btn, com_acc_mnu, com_cd, com_lng*, com_api, com_sys_cfg, com_cnt, com_upld_file, com_saga*) + user CLV/CLT.
- Guard: `GrpcJwtGuard` (module/auths/infrastructure/grpc/guards/grpc-jwt.guard.ts) áp `@UseGuards` cho đa số controller: chấp nhận **JWT hợp lệ hoặc header `x-service-token` == `INTERNAL_SERVICE_TOKEN`** (so sánh timingSafeEqual). Riêng `login`, `verifyToken`, `getCompanyCodeByUserId` không có guard (cần public).
- Permission: `PermissionService.CheckUserPermission` → `AccessMenuServiceImpl.checkUserPermission` (module/access-menu/access-menu.service.ts): CLT/CLV bypass (:29); kiểm company-level `public.com_acc_mnu` (url + use_flg), role-level `${schema}.com_acc_role` (act_flg), button-level `com_acc_role_btn` (OR logic nhiều role).

**5. Giao tiếp** [ĐX]: chỉ gRPC server (vào từ COM BFF và các BFF module khác). Không message broker. Gọi xuyên tenant bằng nhiều `DataSource`.

**6. DB / entity / migration** [ĐX]:
- ORM TypeORM, `synchronize: false` (type-orm-config.ts), `migrationsRun: false`. Entity chính: `CompanyEntity (com_co, PK co_cd)`, `AdminUserEntity (com_usr, PK usr_id varchar)`, `RoleEntity (com_role)`, `UserRoleEntity (com_usr_role)`, `MenuEntity (com_mnu)`, `ButtonEntity (com_btn)`, `MenuButtonEntity (com_mnu_btn)`, `AccessMenuEntity (com_acc_mnu: company↔menu)`, `AccessRoleEntity (com_acc_role: access menu↔role)`, `AccessRoleButtonEntity (com_acc_role_btn)`, `CompanyCodeEntity (com_cd, PK 3 cột)`, `CountryEntity (com_cnt)`, `LanguageEntity (com_lng)`, `LanguageKey/Module/Translation (com_lng_k, com_lng_k_mod, com_lng_k_tr)`, `CommonApiEntity (com_api, PK (ref_id, ref_seq))`, `AdmSysCfgEntity (com_sys_cfg)`, `UploadedFileEntity (com_upld_file)`, `ComSagaEntity/ComSagaStepEntity (com_saga, com_saga_step)`; quan hệ ManyToOne/OneToMany như grep (access-menu→company/menu, access-role→access-menu/role, ...). Có file `entities/user.entity.ts` với `@Entity` đã comment (dead).
- Migration: chỉ **7 file** (database/migrations/17175457…–17175473…), tập trung vào SEOYOUNG/SAMBU (cột Hàn Quốc cho com_co, bảng identity cho `saas_sambu`, ChangeUserIdColsToVarchar...). Nhiều migration dùng guard `current_database() = 'saas_sambu'` (CreateSambuIdentityTables). Bảng tenant thực tế được tạo bằng cách **`CREATE DATABASE saas_<schema> TEMPLATE "$DB_TEMPLATE"` rồi `ALTER SCHEMA saas RENAME TO <schema>`** (module/companies/company.service.ts:429-452) — tức schema tenant bắt nguồn từ một DB template ngoài repo, KHÔNG từ migration.
- Dùng raw SQL rất nhiều (auth.service.ts, access-menu.service.ts, company.service.ts...).
- Seeder: `seed-seoyoung*`, `seed-hrm-*`, `seed-sambu-users` (script yarn `seed:all`); chứa dữ liệu 107 user SEOYOUNG (comment data-source.ts:14-16).

**7. Tính năng thật** [ĐX từ gRPC controllers/proto]: login/verify token/lấy company code theo domain; CRUD company & provisioning tenant; CRUD menu/button/menu-button; gán menu cho company (`updateMenuByCompany`) và phân quyền role↔menu↔button; role CRUD/copy/saveAuthority; user & admin user CRUD, đổi/reset mật khẩu, me; ngôn ngữ (translation, my language context, quản lý key/language/import); mã chung (com_cd) + upload; country; system config (cons-info-popup); API monitor (com_api) + saga recovery (common-saga).
- **Luồng đầu-cuối 1 — Login**: FE `LoginForm` (COM FE) hoặc `saas-portal/src/app/login/page.tsx:218-257` → query `getCompanyCodeByUserId` (domain email) → mutation `login` → BFF `AuthsResolver.login` (@Public) → `AuthsService.login` gRPC `AuthService.Login` (+metadata usrCoCd/loginByUserId nếu login bằng userId) → COM `TenantSchemaInterceptor` → `AuthService.login` → trả `{usr, token, lang}` → FE lưu `localStorage.authToken`, cookie `token`+`hcUserData` (domain gốc) → redirect `/`.
- **Luồng 2 — Cấp tenant**: BFF `updateMenuByCompany` → `GrpcAccessRoleController.updateMenuByCompany` (access-roles/grpc-access-role.controller.ts:80-125) → `updateAccessMenu` → nếu không phải CLT: `genDBForNewCompany` (CREATE DATABASE) → `autoCreateRoleForCompany` → `autoUpdateMenuForRole` → `autoAddRoleButtons`. (Tenant được tạo như tác dụng phụ của việc gán menu; chưa có luồng "tạo tenant" tường minh.)

**8. Test/CI/Deploy** [ĐX]:
- Test: 14 spec (access-roles, admin-users, auths, companies, menu-buttons, menus, roles; controller+service), ~215 `it(`. `test/app.e2e-spec.ts` là template mặc định (expect 'Hello World!' — không hợp lệ cho app gRPC). `auths/test/auth.service.spec.ts` import `AdminUser` từ `src/entities` — **không tồn tại** (entity tên `AdminUserEntity`) và mock thiếu `CompanyEntity/DataSource/TenantDataSourceManager` mà service hiện cần ⇒ spec auth nhiều khả năng đã hỏng [ĐX về import; GĐ về hỏng khi chạy, chưa chạy thử]. Không có test cho tenant interceptor, access-menu permission, company provisioning.
- CI (`.gitlab-ci.yml` include `deployment/.gitlab-ci-{dev,uat,sy-uat}.yml`): build image → push `${REGISTRY_HOST}/saas/factory-com-backend-service:<tag>-<sha>` → `docker run` trên runner `saas-be-dev` kèm mount `/data/factory-com-storage-dev` (upload file lưu đĩa local, `FILE_STORAGE_PATH`), giới hạn 2g RAM/1 CPU; env sinh bằng `envsubst < env/.env.template`. Môi trường: dev, uat, sy-uat (SEOYOUNG UAT). Không có stage test/lint trong CI. Dockerfile.prod multi-stage + `tini`, `node` user; Dockerfile gốc đơn giản chạy `yarn start`.

**9. Rủi ro / dở dang** [ĐX trừ ghi chú]:
- **Secret trong git**: `.npmrc` được track và chứa **GitLab PAT thật (tiền tố `glpa…`)** (kiểm tra: `git ls-files .npmrc`; giá trị che). Tương tự trong `COM/factory-com-bff/.npmrc`; `COM/factory-com-frontend/.npmrc` chứa token nhưng không track (ignored, dòng 34 .gitignore). Các repo khác dùng `${SAAS_…}` biến env (an toàn). Cần thu hồi/rotate token.
- `env/.env.dev|.local|.saas|.template` được **track trong git** (backend, bff, frontend, portal) — chưa đọc nội dung nên chưa biết có secret không [cần rà soát].
- JWT sống 300 ngày, không revoke, logout chưa implement.
- `TenantSchemaInterceptor` ưu tiên metadata `usrcocd` hơn coCd trong JWT và chỉ verify JWT khi có (tenant.interceptor:59-64) ⇒ client gọi trực tiếp gRPC (không qua BFF) có thể tự chọn tenant; được bảo vệ chỉ bởi mạng nội bộ + guard cho từng RPC. Hiện chưa thấy cơ chế mTLS. Ngoài ra `metadata.get(...)` được gọi trước khi kiểm `metadata` null (:53-55) → lỗi nếu metadata undefined.
- `GrpcJwtGuard` nhận `x-service-token` thay JWT → mọi caller có token nội bộ đều qua guard, nhưng khi đó `metadata.user` không được set → code controller dùng `metadata.user as JwtPayload` (vd grpc-access-role.controller.ts:84) sẽ crash `undefined`.
- Raw SQL nối chuỗi `${schema}` (đã sanitize alnum/underscore ở `getSchemaByUsrCoCd`, nhưng `genDBForNewCompany` chèn `process.env.DB_TEMPLATE` và schema vào `CREATE DATABASE` — sanitize regex có ở đầu hàm).
- `checkUserPermission`: `button` có thể null → `button.btnId` (access-menu.service.ts:103) ném TypeError nếu mã nút không tồn tại. Cũng `isCLT` bypass dựa trên `usrCoCd` truyền vào.
- Nhiều `console.log` (69 chỗ) kể cả `Login With CoCd`, `[LangContext]`...
- Dead code: `module/companies/templates/*.ts` (~2900 dòng SQL template mrp/wms/mes/lgs, **toàn bộ bị comment** `/* ... */`) + hằng `SCHEMA_VERSION_*` + `makeQueryInsertModule` bị comment ⇒ cơ chế provisioning theo template đã bị bỏ, chuyển sang template DB.
- `tradepartner` có trong contract nhưng không có module; `cons-info-popup`, `common-saga` (saga recovery crons) — chưa thấy scheduler (GĐ: ở service khác); `README` thiếu mô tả kiến trúc tenant.
- Phụ thuộc package proto 0.8.73 không tái hiện được từ local.
- Mapping tenant/schema đặc biệt cho SEOYOUNG (`SY → iz_main → saas_sy`) hard-code (shared/constant.ts:11, tenant-datasource.manager.ts:16-37); tên tenant SAMBU hard-code trong migration.
- `getUsers` lọc `usr_sts = '1'` kiểu string trong khi entity dùng bool (auth.service.ts getAll) [GĐ: có thể lỗi kiểu].

---------------------------------------------------------------------------
## 5. `COM/factory-com-bff`

**1. Mục đích** [ĐX]: BFF GraphQL cho COM (cổng duy nhất FE COM và portal gọi): 63 query/mutation; dịch GraphQL → gRPC COM backend. Git: 189 commit, 2024-09-02 → 2026-06-30.

**2. Stack** [ĐX]: NestJS `^11.1.6` (common/core) nhưng `@nestjs/microservices ^10.4.1`, `@nestjs/platform-express ^10` (lệch major), `@nestjs/graphql ^13.1` + `@nestjs/apollo ^12.2` + `@apollo/server ^4.11` (code-first, `autoSchemaFile src/schema.gql`), `graphql-upload ^13` (upload ảnh), `cookie-parser`, `@nestjs/passport` (khai báo nhưng không thấy dùng guard passport — GĐ), `@nestjs/typeorm`+`typeorm` (khai báo, không thấy module DB trong app.module — GĐ dư thừa), Jest 29.

**3. Cấu trúc & entry** [ĐX]: `src/main.ts` (global prefix `rest`, cookieParser, CORS theo `CORS_ALLOWED_ORIGINS`, `graphqlUploadExpress` max 10MB/1 file); `src/app.module.ts` (Apollo, client gRPC `FactoryPackage` tới `COM_GRPC_ENDPOINT`, 2 APP_GUARD + 2 APP_INTERCEPTOR). Mỗi domain = `*.resolver.ts` + `*.service.ts` + `models/` (access-roles, access-role-button, admin-users, auths, buttons, common-codes, companies, lang, language-management, menu-buttons, menus, roles, users, common/file). `src/common/{guards,interceptors,grpc,config,decorators}`.
- Resolver (63 operation): auth(login, getCompanyCodeByUserId), admin-users (13), roles (7), menus (7), companies (5), language-management (10), lang (4), buttons (3), menu-buttons (3), access-roles (3), common-codes (3), access-role-button (1), users (1), file upload (1). `api-monitor`/`system-config`/`country`/`tradepartner` của COM backend **không có resolver tương ứng ở BFF này** [ĐX qua liệt kê resolver] (có thể phục vụ BFF module khác).

**4. Auth** [ĐX]:
- `AuthGuard` (APP_GUARD) lấy token từ `Authorization: Bearer` hoặc cookie `token`, rồi **gọi gRPC `AuthService.VerifyToken` cho MỖI request** (common/guards/auth.guard.ts:30-40; auths.service.ts verifyToken) → thêm 1 round-trip + phụ thuộc COM backend; `@Public()` cho AuthsResolver.
- `PermissionGuard` (common/guards/permission.guard.ts): bỏ qua nếu user CLT/CLV (:15); lấy rule theo tên field GraphQL trong `PermissionMap` (common/config/permission-map.ts, chỉ ~12 entry: role + user management); `if (!rule) return true` (:19) → **mặc định cho phép**; `url` lấy từ args hoặc header `x-menu-url` (client điều khiển), `buttonCode` từ header `x-button-code`; gọi `PermissionService.CheckUserPermission`. ⇒ các resolver company/menu/button/language/common-code chỉ được bảo vệ ở mức đã đăng nhập (kèm checks ở service backend nếu có).
- `EntityBaseInterceptor` tự gán `creUsrId/updUsrId` từ JWT vào input; `HttpContextInterceptor`+`RequestContext` (AsyncLocalStorage) chuyển token sang gRPC metadata (`GrpcMetadataFactory`).
- `FileController` `GET /rest/api/com-upload-file/uploads/*`: chặn `..`, CLT xem tất, tenant khác chỉ xem thư mục `<coCd>/` của mình (common/file/file.controller.ts:25-36).
- CSRF Apollo: `csrfPrevention.requestHeaders` + FE gửi `apollo-require-preflight`.

**5. Giao tiếp**: GraphQL (vào) + gRPC (ra) — env `COM_GRPC_ENDPOINT`, `PORT`, `CORS_ALLOWED_ORIGINS` (env/.env.template). Không broker.

**6. DB**: không dùng (dù có dependency typeorm).

**7. Tính năng**: xem danh sách resolver ở mục 3. Luồng ví dụ `UpdateRole`/`SaveAuthority` yêu cầu `x-button-code` (permission-map.ts:15-33).

**8. Test/CI/Deploy** [ĐX]: **0 spec** (`find -name '*.spec.ts'` = 0); chỉ `test/app.e2e-spec.ts` (template 'Hello World!' không còn đúng với app GraphQL). CI giống backend (dev/uat/sy-uat; docker run). Dockerfile.prod multi-stage, healthcheck `wget`, user `node`.

**9. Rủi ro** [ĐX]: `.npmrc` track token (xem mục 4 #9); mix NestJS 11 core với platform-express/microservices 10; permission default-allow + url/button do client cung cấp; schema.gql sinh vào `src/` (cần cwd ghi được); không test; `import { Res }` thừa, `console.log('PERMISSION GUARD IS RUNNING')` (permission.guard.ts); verify token qua gRPC mỗi request (hiệu năng + SPOF); thông báo lỗi `GraphQLError(error.details)` có thể lộ chi tiết nội bộ.

---------------------------------------------------------------------------
## 6. `COM/factory-com-frontend`

**1. Mục đích** [ĐX]: FE quản trị COM ("Common admin") — các trang: `company-management`, `company-access-control` (gán menu cho company), `menu-management`, `button-management`, `role-authority`, `admin-menu-button-authority`, `admin-user-management`, `user-management`, `login`, `403`, `index`. Người dùng: admin CLV/CLT và admin từng company (tenant). Git: 356 commit, 2024-08-19 → 2026-05-15. Branding Sambu/Valor (components/Login: SambuLogo, ValorLogo).

**2. Stack** [ĐX package.json]: Next `^16.2.3` **Pages Router** (`src/pages`, `_app.tsx`) với Turbopack, React `^19.0.5`, `@apollo/client ^3.11.0-rc.2` + `@apollo/experimental-nextjs-app-support`, `apollo-upload-client`, GraphQL Code Generator (client-preset; `codegen:dev` sinh `src/graphql/client.generated.ts` 4162 dòng, `types.generated.ts` 878), zustand ^4.5, antd ^6.2.1, `@clt-saas-ui/saas-common-ui 0.1.38`, `@tanstack/react-table`, i18next/react-i18next, tailwind ^3.4, jwt-decode, js-cookie, ESLint 9, Yarn. `"type": "module"`.

**3. Cấu trúc & entry** [ĐX]: `src/middleware.ts` (kiểm cookie `token`; không có → redirect `NEXT_PUBLIC_PORTAL_URL/login`), `src/pages/_app.tsx` (ApolloProvider + I18nextProvider + `LayoutGate`), `src/components/<Feature>/` (UI từng trang), `src/components/Authorization/{RouteGuard,AppGuard,LayoutGate}.tsx` (kiểm menu được phép qua `useMenuPermissions`), `src/graphql/{client.ts,button-context.link.ts,error.link.ts,queries}`, `src/stores/*` (zustand), `src/utils/hooks/*` (useMenuPermissions, useApplicationMenuByUserId...). Build `outputFileTracingRoot: path.join(__dirname,'../../')` (monorepo-ish).

**4. Auth** [ĐX]: token JWT lưu cookie `token` bằng js-cookie (**không httpOnly**), Apollo `authLink` thêm `Authorization: Bearer` + `x-menu-url` (pathname) + `x-button-code` (buttonContextLink); `RouteGuard` kiểm `allowedRoutes` phía client; logout = xoá cookie `token, hcUserData, refreshToken` theo base domain (utils/auths/cookie.client.ts, logout.ts). `LoginForm` COM (components/Login/LoginForm/index.tsx:29-45) vẫn ghi cookie `token/user/usrId/isAdm/currentRoleId` không `domain` và gửi `coCd: ''` — trang `/login` nội bộ nhưng middleware luôn đẩy sang portal khi thiếu cookie ⇒ khả năng là luồng cũ [GĐ].

**5. Giao tiếp**: GraphQL tới `NEXT_PUBLIC_BFF_URL/graphql` (client.ts:46-52); upload qua `apollo-upload-client`.

**6. DB**: không.

**7. Tính năng thật vs stub** [ĐX]:
- Thật (gọi BFF): company-management, company-access-control, menu-management, button-management, role-authority, admin-menu-button-authority, admin-user-management, user-management.
- **Stub/mock**: `pages/item-general` dùng `mockData` tĩnh (`../../public/static/item-general/mock-data`, :6,18); `pages/api-button-mapping` dùng `public/static/api-button-mapping/data` tĩnh; `pages/button/index.tsx` là trang demo "Button Testing" của component; `pages/api/hello.ts` template.
- BFF có `language-management` (10 op) nhưng **không có trang FE tương ứng** trong repo này [ĐX qua liệt kê pages; có thể thuộc FE khác].

**8. Test/CI/Deploy**: **0 test** (không jest/cypress, không script test). CI giống backend (dev/uat/sy-uat, runner `saas-fe-dev`, `saas-fe-uat`), image `saas/factory-com-frontend`.

**9. Rủi ro** [ĐX]: cookie token JS-readable (XSS → lấy token 300 ngày); phân quyền route/menu chỉ ở client (đúng tắc thì BFF + backend kiểm lại — nhưng PermissionMap mặc định allow); `window.location.reload()` khi đổi user (client.ts:33-35); không test; `test.html` rác ở root repo; `README.md` là template create-next-app; common-ui pin 0.1.38.

---------------------------------------------------------------------------
## 7. `saas-portal` (hiện hành)

**1. Mục đích** [ĐX]: cổng đăng nhập + launcher cho toàn bộ SaaS. Sau login, trang `(dashboard)/page.tsx` hiển thị thẻ hệ thống (SNY dashboard, COM, MRP, MES, WMS, LGS, SEOYOUNG – ProMES) lọc theo giao của `getApplicationMenuByCompanyCode` (menu company được cấp) ∩ `getApplicationMenuByUserId` (menu user được cấp); CLV/CLT luôn có COM (page.tsx:~180); nếu chỉ còn 1 hệ thống → tự chuyển hướng; không có → trang "No Access". Còn có `profile` (AccountInformation, SecuritySettings), `logout`, đa ngôn ngữ en/vi/ko (`i18n/config.ts`). Git: 73 commit, 2024-04-04 → 2026-05-13, tác giả chính "Dai Ho".

**2. Stack** [ĐX]: Next `^16.2.3` **App Router** (`src/app`, Turbopack), React ^19.0.5, Apollo Client ^3.11 (+ experimental-nextjs-app-support), GraphQL Codegen ^6 (schema lấy từ `${NEXT_PUBLIC_BFF_URL}/graphql`, codegen.setup.ts), antd ^6.2.3, flowbite-react ^0.7 + flowbite ^4, styled-components ^6, zustand, i18next ^25 + react-i18next ^16, js-cookie + jwt-decode, tailwind ^3.4, `@clt-saas-ui/saas-common-ui 0.1.36`, ESLint 9, Yarn 1, `.nvmrc` = v18.16.0 (không khớp yêu cầu Node của Next 16 — Next 16 yêu cầu Node ≥ 20 [GĐ]).

**3. Cấu trúc/entry** [ĐX]: `src/app/layout.tsx` ("use client", NavbarProvider + ApolloProviderWrapper + I18nextProvider + `LanguageLoader` tải bản dịch từ BFF `getLanguageTranslation`), `src/proxy.ts` (Next 16 proxy ≙ middleware: chỉ chuyển `/login` nếu thiếu cookie `hcUserData` hợp lệ JSON có `usrId`, matcher loại `api,_next,login,images`), `src/app/login/page.tsx` (570 dòng), `src/app/logout/page.tsx`, `src/app/libs/set-cors-cookie*.ts`, `src/apollo/clients.ts` (BFF `/graphql`, header `apollo-require-preflight`, token từ `localStorage.authToken`), `src/graphql/client.graphql` (~45 operation, nhiều operation admin còn tồn tại từ khi tách từ COM-FE nhưng portal chỉ dùng login/menu/language/me).

**4. Auth/SSO** [ĐX]:
- Login: lấy domain email → `getCompanyCodeByUserId` → `login(coCd)` → lưu `localStorage.authToken`, `localStorage.coCd`; cookie `hcUserData` (JSON: isAdm, usrId, usrNm, usrEml, coCd, coNm, usrRoles) và cookie `token` set **qua JS (`document.cookie`/js-cookie)** với `domain=NEXT_PUBLIC_ROOT_DOMAIN`, **`secure: false`, `httpOnly: false`**, `SameSite=lax/strict` (login/page.tsx:262-291; libs/set-cors-cookie.client.lib.ts:40-46). Sau đó `sendAllCORSAuthCookie()` bắn XHR `withCredentials` tới các FE MES/LGS/MRP/SY để các domain khác nhận cookie.
- `proxy.ts` **chỉ kiểm sự tồn tại cookie `hcUserData`, không verify chữ ký/hạn JWT** → chỉ là điều hướng UX; kiểm soát thật ở BFF/backend.
- Phân quyền hiển thị launcher ở client dựa trên `jwtDecode(token).usrCoCd` (page.tsx).

**5. Giao tiếp**: GraphQL (COM BFF) + biến `NEXT_PUBLIC_{COM,MRP,MES,WMS,LGS,SY,SNY}_URL_FE` cho link hệ thống con; XHR CORS để đồng bộ cookie.

**6. DB**: không.

**7. Tính năng**: login, launcher, profile, logout, i18n. `(dashboard)/example/` là trang mẫu (141 dòng), `template.tsx`.

**8. Test/CI/Deploy** [ĐX]: còn sót `jest.config.js`, `jest.setup.js`, `cypress/`, `__test__/app/page.test.tsx` (test Home dùng MSW `@mock/*`) nhưng **`package.json` không có jest/cypress/testing-library và không có script test** ⇒ test không chạy được; tên package gốc/`__mocks__` còn từ template. CI dev/uat/sy-uat (`saas-fe-dev|uat`), image `saas/portal-frontend`; Dockerfile.{dev,prod,sy.uat}.

**9. Rủi ro** [ĐX]:
- **Mật khẩu lưu plaintext trong localStorage** khi bật "Remember me": `localStorage.setItem('email', …)`, `localStorage.setItem('password', passwordState)` (login/page.tsx:317-318) và tự điền lại (:150-160).
- Token 300 ngày trong cookie không httpOnly/secure (xem trên) + trong localStorage; `localStorage.setItem('lang111', token)` (login/page.tsx:116) lưu token vào khoá rác.
- `secure:false` hard-code kèm comment "Set to true in production"; `console.log` in cả options cookie (set-cors-cookie.client.lib.ts:50).
- Hard-code demo: `item.loclNm === 'SNY' ? NEXT_PUBLIC_SNY_URL_FE` (login/page.tsx:111, comment "Hard Code for demo, remove soon"); fallback permission cứng sny/com khi lỗi (:138-152); `TODO: resolve proto conflict`.
- `deleteAllCORSAuthCookie()` không gọi MRP (thiếu NEXT_PUBLIC_MRP_URL_FE, set-cors-cookie.client.lib.ts:15-19 vs :9-14) → logout không xoá cookie bên MRP [ĐX].
- `.nvmrc` v18 vs Next 16; tests dở dang.

---------------------------------------------------------------------------
## 8. `portal-frontend` (legacy, song song)

Xem 0.2 để biết quan hệ. Tóm tắt 9 điểm [ĐX trừ ghi chú]:
1. Mục đích: bản portal trước đây (login+launcher), tên package `frontend-abc`, git 79 commit, 2025-08-07 → 2026-03-16 (commit đầu bởi "Administrator" → có thể import từ repo khác [GĐ]); remote `saas/portal-frontend`.
2. Stack: Next **13.5.4** App Router, React 18.2.0, Apollo 3.8.8, zustand 4.4.6, antd ^6.2.3 (!), flowbite(-react) ^2.2/^0.7, tailwind 3.3.5, **jest ^29 + testing-library + MSW + cypress ^13**, ESLint 8, common-ui 0.1.6, `exceljs`, `xlsx`, `file-saver` (dư thừa so với portal).
3. Cấu trúc: như saas-portal; `src/middleware.ts` bị comment hoàn toàn (không có route protection ở layer Next); thêm `src/app/configurations/cors-cookie.config.ts`.
4. Auth: cùng cơ chế cookie/localStorage; env `NEXT_PUBLIC_FAC_ROOT_DOMAIN`; query menu truyền `coCd`/`usrId` từ JWT decode (page.tsx diff).
5–6. Như saas-portal / không DB.
7. Tính năng: login, launcher (SNY=Dashboard URL `NEXT_PUBLIC_DASHBOARD_URL_FE`), logout, i18n.
8. Test: 1 unit test (`__test__/app/page.test.tsx`) + 1 cypress (`cypress/e2e/auth.spec.cy.ts`) – cấu hình chạy được. CI chỉ `.gitlab-ci-dev.yml` (+ block staging/uat chạy container `portal-frontend-uat`).
9. Rủi ro: song song 2 codebase trùng lặp (drift, sửa bug phải làm 2 nơi); cùng lỗi mật khẩu plaintext localStorage (login/page.tsx tương đương, diff chỉ khác env); Next 13.5.4 tồn tại lỗ hổng đã biết [GĐ — chưa tra CVE]; nên xác nhận với team portal-frontend còn deploy không.

---------------------------------------------------------------------------
## 9. CÂU HỎI CÒN MỞ / ĐIỂM KHÔNG CHẮC
1. `portal-frontend` còn được deploy ở môi trường nào (staging/uat CI?) hay đã thay hoàn toàn bằng `saas-portal`? (đã thấy cả hai cùng đẩy tên image `saas/portal-frontend`).
2. Nội dung `env/.env.*` được track trong git (backend, bff, frontend, portal): có chứa secret thật (JWT private key, DB password) không? Em không đọc do bị chặn.
3. GitLab PAT (tiền tố `glpa`) trong `.npmrc` track ở COM backend & BFF: còn hiệu lực không? Đã rotate chưa?
4. Bản đã publish thật của `factory-com-protobuf` (0.8.67→0.8.73), `saas-common-ui` (0.1.14→0.1.38), `saas-protobuf` 0.1.78: cần `git fetch` hoặc truy cập registry để audit đủ (local stale).
5. Module `languagemanagement`, `upload_file`, `common_saga`, `tradepartner`: proto chỉ thấy ở các bản mới; `tradepartner` ai implement?
6. Provisioning tenant: DB template `DB_TEMPLATE` (schema `saas`) được tạo/migrate bằng gì? Làm sao tenant DB cũ nhận migration mới (chỉ có script `migration:run:tenant` thủ công)?
7. `x-service-token` / `INTERNAL_SERVICE_TOKEN`: ai gọi COM backend bằng service token (saga recovery cron? BFF module)? Controller dùng `metadata.user` có crash khi chỉ có service token?
8. Các BFF module khác (saas-bff, saas-mrp-bff, …) có thực sự gọi `AuthService.VerifyToken` ở COM? (ngoài phạm vi, chưa kiểm).
9. Scheduler cho saga recovery (`ListRecoverableSagas`) nằm ở đâu?
10. `swagger`, `passport`, `typeorm` trong dependencies của BFF/backend có dùng thật không (không thấy trong code đã đọc).
