# TECH_STACK — Công nghệ sử dụng

> Giai đoạn 00 — Ngữ cảnh dự án. Nhãn: **[ĐX]** đã xác minh (khai báo trong `package.json`/`yarn.lock`/file cấu hình **và** có code dùng, hoặc ghi rõ "chỉ khai báo"), **[GĐ]** suy luận.
> Phiên bản lấy từ `package.json` (khai báo) và `yarn.lock` (resolved) vì `node_modules` không được cài trong các repo. Không chạy build/test.
> Đường dẫn tính từ `d:\HoangHao\CLV\SAAS_Internal\`. Ngày audit 2026-11-28.
> Quy tắc: **chỉ liệt kê là "đang dùng" khi có bằng chứng code**; dependency chỉ khai báo được tách riêng ở mục 11.

## 1. Tóm tắt nhanh

| Lớp | Công nghệ chính |
|---|---|
| Frontend | Next.js 16 / React 19 (MRP, MES, LGS, Portal, COM-FE, SY-FE); **CRA + craco / React 18** (WMS-FE) |
| BFF | NestJS 10 + GraphQL code-first (Apollo Server 4) |
| Service | NestJS 10 gRPC microservice thuần |
| Database | PostgreSQL, database-per-tenant (`saas_<coCd>`) |
| ORM | TypeORM 0.3.x (thực tế ~99% SQL tay/QueryBuilder) |
| Auth | JWT RS256 do COM ký; cookie SSO dùng chung root domain |
| Giao tiếp | GraphQL (FE↔BFF), gRPC (BFF↔service, service↔service), Redis pub/sub + socket.io (MES) |
| Contract | `saas-protobuf` (buf + ts-proto + grpc-java), `factory-com-protobuf` |
| Test | Jest 29 (có file test chủ yếu ở MES/LGS), MSW, Cypress (rất ít) |
| DevOps | GitLab CI, Docker (`docker run` trên host runner), Changesets, Husky |

## 2. Frontend

| Repo | Framework | Phiên bản (lock) | Dữ liệu/State | UI | i18n | Test |
|---|---|---|---|---|---|---|
| `saas-mrp-fe` | Next.js App Router, Turbopack, `src/proxy.ts` | next 16.2.6, react 19.2.6 | Apollo Client 3.14.1 (+ `@apollo/experimental-nextjs-app-support`), GraphQL Codegen (typed-document-node, near-operation-file), zustand 4.5 | `@clt-saas-ui/saas-common-ui` 0.1.38 (112 file import) + antd 6.4.2 (10 file) + Tailwind 3.4 | i18next 25 + react-i18next 16; `en/ko/vi` | Không có |
| `saas-mes-fe` | Next.js App Router | next 16.2.6, react 19.2.6 | Apollo Client 3.8.8, zustand 4.4.6 (10 store), socket.io-client 4.8, `@tanstack/react-table` 8 | saas-common-ui 0.1.38 (96 file) + Tailwind 3.3.5 + flowbite-react; antd chỉ ở 2 file; chart.js 4 + react-chartjs-2 | i18next, bản dịch nạp động từ BFF (`getLanguageTranslation`) | Jest 29 + RTL + MSW 1.x; **2 file boilerplate** (cũ từ 2024-03) |
| `saas-lgs-fe` | Next.js App Router, route group `(home)` | next ^16.2.3, react ^19.0.5 | Apollo Client 3.8.8, zustand ^4.5.2, TanStack Table ^8 | saas-common-ui 0.1.38 + flowbite-react ^0.9 + Radix UI + shadcn-ui ^0.8 + Tailwind 3.3.5 | i18next 25 | Jest 29 (0 test), Cypress component test (5 file) |
| `saas-wms-fe` | **React 18.1 + CRA 5 (`react-scripts` qua `@craco/craco` ^7.1)** | react ^18.1.0, react-router-dom ^6.30 | Redux Toolkit ^2 + react-redux ^9 (10 slice), Apollo Client **^4.1.6** (`fetchPolicy: no-cache`), axios ^1 | antd ^6.3.7 + saas-common-ui 0.1.38 (adapter `Antd*Adapter`, đang chuyển dần sang CLV UI) + Tailwind 3 + flowbite + styled-components + sass | i18next ^21, react-i18next ^11 | Không có |
| `saas-portal` | Next.js App Router, `src/proxy.ts` | next ^16.2.3, react ^19.0.5 | Apollo Client ^3.11, zustand | antd ^6.2.3 + flowbite-react ^0.7 + styled-components + saas-common-ui 0.1.36 | i18next 25 | Còn sót cấu hình jest/cypress và 1 file test nhưng **`package.json` không có jest/cypress** → không chạy được |
| `portal-frontend` (cũ) | Next.js 13.5.4 App Router | react 18.2.0 | Apollo 3.8.8, zustand 4.4.6 | antd ^6.2.3 (!), flowbite, saas-common-ui 0.1.6 | | Jest 29 + RTL + MSW + Cypress 13 (1 unit test + 1 e2e) |
| `COM/factory-com-frontend` | Next.js **Pages Router**, Turbopack | next ^16.2.3, react ^19.0.5 | Apollo ^3.11.0-rc.2, `apollo-upload-client`, GraphQL Codegen client-preset, zustand | antd ^6.2.1, saas-common-ui 0.1.38, TanStack Table, Tailwind 3.4 | i18next | Không có |
| `SEOYOUNG/saas-sy-fe` | Next.js (fork của `saas-mes-fe`) | | | saas-common-ui 0.1.34 | | Không có test cho code mới |
| `saas-common-ui` | Thư viện React, build `tsup` ^8.5.1 (ESM+CJS+dts); site demo Next 14.1.0 (local) | React 18 (local; origin 19) | | flowbite-react 0.7.2, antd ^6.2.1 (peer), `@tanstack/react-table`, `@dnd-kit`, dayjs, lodash, Tailwind 3.3.5 (preset `src/clv-preset.ts`) | | 0 test/story |

Công cụ FE chung [ĐX]: ESLint 9 flat config (WMS-FE/MRP-FE/MES-FE/LGS-FE/portal), Prettier 3, Husky 8; exceljs 4.4 cho export Excel; `jwt-decode`, `js-cookie`. Yarn v1. Dockerfile dùng Node 20 trong khi `.nvmrc` ở nhiều repo là v18.16.0 (mâu thuẫn với Next 16 vốn cần Node ≥ 20.9 [GĐ về yêu cầu của Next]).

## 3. Backend

### 3.1 BFF

| Repo | Framework | Chi tiết |
|---|---|---|
| `saas-mrp-bff` | NestJS 10.4.22 (`@nestjs/graphql` 12, `@nestjs/apollo` 12, `@apollo/server` 4.13.0, code-first, `sortSchema`) | 106 resolver, 164 Query + 123 Mutation (MRP); DataLoader 2.2; `jsonwebtoken` (RS256); cổng 9094 |
| `saas-wms-bff` | NestJS ^10.2.10, Apollo Server ^4.9.5, GraphQL ^16.8.1 | 188 op WMS; `wms-mobile.operations.graphql` cho PDA; cổng 9095 |
| `saas-bff` | NestJS 10.4.22, Apollo 4.13.0, socket.io 4.7.5 (cố định bằng `resolutions`) | MES 119 / LGS 68 / COM 14 / Auth 2 op; Redis (qua `RedisService` của `saas-protobuf`) |
| `COM/factory-com-bff` | NestJS core `^11.1.6` nhưng `microservices`/`platform-express` ^10 (lệch major), `@nestjs/graphql` ^13.1, `@nestjs/apollo` ^12.2, `graphql-upload` ^13 | 63 op; AuthGuard gọi gRPC `VerifyToken` mỗi request |
| `SEOYOUNG/saas-sy-bff`, `saas-sy-api` | Fork `saas-bff` (package name `@factory/saas-bff`) | `saas-sy-api` = "SAAS Public API Hub": 45 REST controller + Swagger |

Cấu hình chung [ĐX]: `setGlobalPrefix('rest')`, `cookie-parser`, body limit 50MB, `ValidationPipe`, `GraphQLContextInterceptor` + AsyncLocalStorage để chuyển JWT sang metadata gRPC; `introspection` tắt ở production; CSRF prevention Apollo bật. TypeScript: `strictNullChecks:false`, `noImplicitAny:false`.

### 3.2 Service

| Repo | Framework | Chi tiết |
|---|---|---|
| `saas-mrp-service` | NestJS 10.4.22 gRPC (`@nestjs/microservices` 10.3, `@grpc/grpc-js` 1.14.3) | TypeORM 0.3.30 + `pg` 8.21.0, `@nestjs/jwt` 11, `@nestjs/schedule` 4 (`ScheduleModule.forRoot()` nhưng **0** `@Cron/@Interval/@Timeout`), `lru-cache` 7.18, exceljs 4.4.0 (51 call-site), ESLint 10 + plugin `sonarjs` |
| `saas-wms-service` | NestJS ^10.2.10 gRPC, `@grpc/grpc-js` ^1.9.14 | TypeORM ^0.3.18, `pg` ^8.11.3, `@nestjs/jwt` ^11.0.2, `@nestjs/schedule` ^4.1.1 (cron `daily-stock` 01:00 Asia/Ho_Chi_Minh), exceljs ^4.4.0, **bwip-js** ^4.1.1 (sinh barcode), `lru-cache` |
| `saas-mes-domain` | NestJS 10.4.22 gRPC thuần | TypeORM 0.3.29 + `pg`, `@nestjs/schedule` (1 cron), `@nestjs/jwt` 11, exceljs, date-fns, dayjs, lodash. `lru-cache` được import nhưng không khai báo trong `package.json` (phụ thuộc bắc cầu) |
| `saas-lgs-service` | NestJS 10.2.10 gRPC thuần | TypeORM ^0.3.20 + `pg` ^8.11.3, `@nestjs/jwt` ^11.0.2, `@nestjs/axios`, `nestjs-typeorm-paginate`, `lru-cache` |
| `COM/factory-com-backend-service` | NestJS ^10 gRPC thuần | TypeORM ^0.3.20 + `pg` ^8.12 + `typeorm-naming-strategies`, `@nestjs/jwt` ^10.2, bcrypt ^5.1.1, `@grpc/grpc-js` ^1.10 |
| `SEOYOUNG/saas-sy-service` | Fork `saas-mes-domain` (package `@factory/domains`) | Thêm 4 domain `fcom` (business-partner, specification, user-warehouse, common) |

### 3.3 Legacy (tham chiếu, ngoài stack hiện hành)

| | `WMS/mrp` | `WMS/wms` |
|---|---|---|
| Ngôn ngữ/Framework | Java 1.8, Spring Boot 2.4.1 (Gradle) | Java 1.8, Spring Boot 2.5.5 (Gradle) |
| Truy cập dữ liệu | MyBatis (`mybatis-spring-boot-starter` 2.0.1): 144 mapper XML, 726 statement, 0 JPA | MyBatis 2.0.1: 90 mapper XML, 0 chỗ `${}` (không nội suy) |
| DB driver | PostgreSQL JDBC 42.2.19; còn `libs/ojdbc8.jar` (Oracle, di sản) | PostgreSQL 42.2.19 |
| Bảo mật | Spring Security + `java-jwt` 3.3.0, 64 `@PreAuthorize` trên 397 endpoint | Spring Security + `java-jwt` 3.3.0 + `jjwt` 0.6.0 |
| Báo cáo | Apache POI 4.1.0, opencsv | POI 4.1.0, barcode (barbecue/okapibarcode) |
| FE | Webix 7.0.0 + SCSS | CRA 5 + React 18 + antd ^4.21 + RTK 1.8 |
| Khác | Thymeleaf, WebSocket (tắt), Spring Mail, Actuator + Micrometer Prometheus | springdoc-openapi 1.5.9; Hikari max 3 |
| Test | JUnit 4.12 (không thấy test) | 1 file `WmsApplicationTests.java` |

## 4. Database và ORM

| Hạng mục | Chi tiết |
|---|---|
| Engine | PostgreSQL [ĐX]: `pg` + `type:'postgres'` trong `tenant-datasource.manager.ts` |
| Mô hình tenant | 1 database `saas_<coCd>` + schema `<coCd>`; COM dùng DB chính (schema `public`) cho CLV/CLT; SEOYOUNG `SY` → `saas_sy`/`iz_main` |
| ORM | TypeORM 0.3.x; `synchronize:false`; `SnakeNamingStrategy` ở WMS/LGS/COM (MES không gắn) |
| Cách truy cập thực tế | Raw `.query()` và QueryBuilder chiếm gần hết; không dùng `manager.find*` (MRP) |
| Migration | Không có cho MRP/WMS/MES/LGS (script trỏ thư mục không tồn tại). COM có 7 migration cho SEOYOUNG/SAMBU; tenant mới tạo từ `DB_TEMPLATE` |
| Pool/Cache | `extra.max=3` mỗi tenant; LRU 30 tenant, TTL 10 phút |
| Dev DB | Một PostgreSQL dùng chung host nội bộ (cổng `54325`); không chép user/password |

## 5. Xác thực và phân quyền

| Thành phần | Công nghệ | Bằng chứng |
|---|---|---|
| Phát hành token | JWT **RS256**, key `JWT_PRIVATE_KEY`/`JWT_PUBLIC_KEY` (env), `expiresIn: '300d'` | `COM/factory-com-backend-service/src/module/auths/auth.module.ts:18` |
| Xác minh | `jsonwebtoken` ở BFF (`jwt-auth.service.ts:16`); `@nestjs/jwt` `verifyAsync` ở service (`grpc-jwt.guard.ts:60`) | MRP/WMS/MES/LGS |
| Mật khẩu | `bcrypt` | COM backend |
| Service-to-service | Header `x-service-token` = `INTERNAL_SERVICE_TOKEN`, so sánh `timingSafeEqual` | `grpc-jwt.guard.ts` |
| Phân quyền menu/nút | `MESPermissionGuard` (BFF) → COM `PermissionService.CheckUserPermission`; map `mes-permission-map.ts` (74 key, chỉ MES) | fail-open khi không có rule |
| SSO | Cookie `token` + `hcUserData` ghi từ JS với `domain=NEXT_PUBLIC_ROOT_DOMAIN` | `saas-portal/src/app/login/page.tsx:262-291` |
| Legacy | Spring Security + JWT cookie, `PageAuthFilter` theo `router-definitions.yml` (79 page id) | `WMS/mrp` |

Không dùng: Passport (có dependency `@nestjs/passport` ở COM BFF nhưng không thấy guard passport), OAuth/OIDC, refresh token.

## 6. API và tích hợp

| Giao diện | Công nghệ | Ghi chú |
|---|---|---|
| FE ↔ BFF | GraphQL (Apollo), GraphQL Codegen (MRP/MES/COM/portal/LGS); **WMS-FE dùng script tự viết `scripts/gen-client-js.js`** (không dùng `@graphql-codegen` dù có trong devDependencies) | `src/graphql/client.graphql` MRP 2.033 dòng/202 op, WMS 1.880/148 op, MES 1.649/97 op, LGS 68 op |
| BFF ↔ Service | gRPC (`@nestjs/microservices`, `@grpc/grpc-js`), proto từ package npm | Plaintext |
| REST | Chỉ còn: upload file (COM-BFF `graphql-upload`, REST `com-upload-file`), `ApiMonitorController` (MRP-BFF), mobile login `POST /rest/api/auth/mobile/login` (`saas-bff`, `saas-wms-bff`), `saas-sy-api` (45 controller + Swagger) | |
| Contract | `saas-protobuf`: 254 `.proto` (agent đếm 197 service, 754 rpc); `factory-com-protobuf`: ~18 `.proto` (origin) | `buf` ^1.32.1 (buf.gen.yaml v1) + `stephenh-ts-proto` v1.163.0 (`nestJs`, `addGrpcMetadata`, `useDate`); Java: `protoc` 24.4 + `protoc-gen-grpc-java` 1.58.0, Gradle 8.5/JDK 21; COM: buf v2 + ts-proto ^2.11.4 |
| Tích hợp ngoài hệ | Legacy có client gọi Bravo (kế toán), Logistic, MES (`WMS/mrp/.../publicAPIs`); **stack mới không có tương đương Bravo** (0 file `bravo` trong `saas-mrp-service/src`); `public-apis/*` ở MRP service là stub | |
| Mobile (PDA) | GraphQL `wmsMobile*`, `mobileLogin`, `createPDAHist`, `createPackingConfirm`; app PDA **không nằm trong workspace** | `saas-wms-bff/wms-mobile.operations.graphql` |

## 7. Hàng đợi/Messaging và thời gian thực

| Công nghệ | Dùng ở đâu | Bằng chứng |
|---|---|---|
| **Redis** (ioredis ^5, qua `RedisService` trong `saas-protobuf/src/redis`; hỗ trợ `REDIS_MODE` cluster/single, `REDIS_CLUSTER_NATMAP`) | `saas-mes-domain` (publish), `saas-bff` (subscribe) | `domain.line.service.ts:329`; `redis-propagator.service.ts` |
| **socket.io** 4.x | `saas-bff` (server, `ENABLE_WS`), `saas-mes-fe` (client) | `socket-state.adapter.ts`; `useWebsocket.tsx` |
| **Saga** (orchestration) | `SagaRunner` ở `saas-wms-bff`/`saas-mrp-bff`; trạng thái ở COM (`com_saga`, `com_saga_step`) | `saas-wms-bff/src/common/saga/*` |
| Kafka / RabbitMQ / SQS / Bull | **Không có** | không có dependency/env tương ứng ở các repo trong phạm vi |
| `@nestjs/schedule` | WMS cron `daily-stock` (có chạy); MES `@Cron('00 00 * * *')` lịch sử line-map (nhiều khả năng không chạy, thiếu provider `DataSource`); MRP khai báo nhưng 0 job (saga recovery chạy bằng `setInterval` ở BFF) | |

## 8. Testing

| Repo | Framework | Số file test | Ghi chú |
|---|---|---|---|
| `saas-mrp-fe` | — | 0 | |
| `saas-mrp-bff` | Jest 29 + ts-jest/swc | 39 | Toàn bộ là MES/Logistics, **0 test MRP** |
| `saas-mrp-service` | Jest (config e2e) | 0 | `test/jest-e2e.json` chỉ là cấu hình |
| `saas-wms-fe` | — | 0 | |
| `saas-wms-bff` | Jest | 1 | `auth.service.spec.ts`; script `test` trỏ `test/jest.config.js` không tồn tại |
| `saas-wms-service` | — | 0 | script `test` trỏ `test/jest-e2e.json` không tồn tại |
| `saas-mes-fe` | Jest 29 + RTL + MSW 1.x | 2 | Boilerplate cũ (2024-03) |
| `saas-bff` | Jest 29 + `@swc/jest` | 40 | `*.resolver.test.ts` + `*.recipe.test.ts` cho MES; không test guard/auth/websocket/redis |
| `saas-mes-domain` | Jest 29 + ts-jest | 32 | Một số test stale (import module `category`/`material` không tồn tại); chưa có test cho `UserContextStorage`/tenant |
| `saas-lgs-fe` | Jest + Cypress component | 0 Jest, 5 Cypress | |
| `saas-lgs-service` | Jest | 1 (`.spec.ts`) | `yarn test` dùng `testRegex .test.ts$` nên chạy 0 test |
| `factory-com-backend-service` | Jest 29 | 14 spec (~215 `it`) | `auth.service.spec` import `AdminUser` không tồn tại → nhiều khả năng hỏng; chưa chạy thử |
| `factory-com-bff`, `factory-com-frontend`, `saas-common-ui`, `factory-com-protobuf` | — | 0 | |
| `saas-protobuf` | Jest | 1 (proto `payment`, mẫu cũ) | |

(Số file test: tôi đếm lại bằng lệnh cho 11 repo `saas-*`; COM và `saas-protobuf` theo agent.) Không chạy được test nào trong lần audit này, nên **không biết test hiện pass hay fail**.

## 9. DevOps và triển khai

| Hạng mục | Công nghệ | Bằng chứng |
|---|---|---|
| Nguồn/Git | GitLab nội bộ (`gitlab.cyberlogitec.com.vn`, `http://`); nhiều repo độc lập, workspace gốc **không phải git repo** | `git remote -v` |
| CI | GitLab CI: `build → deploy → clean`; MR vào `develop`/`uat` build image, push `develop`/`uat` deploy | `*/deployment/.gitlab-ci-{dev,uat}.yml` |
| Container | Docker: `Dockerfile.dev|prod` (node:20-alpine/bullseye; prod multi-stage + `tini` + `USER node` + HEALTHCHECK `wget`); WMS-FE prod: `nginx:1.27-alpine` | `*/deployment/Dockerfile.*` |
| Deploy | `docker run -d --env-file` trực tiếp trên host runner (`--memory=2g --cpus=1.0 --restart always`) | pipeline |
| Môi trường | `dev`, `uat`, `sy-uat`. **Không có prod** trong repo | include production bị comment |
| Cấu hình | `envsubst < env/.env.template` với biến CI/CD; FE bake env lúc build | pipeline |
| Registry npm (GitLab Package Registry, http) | project 1129 `@clv-factory-saas`; 1128 `@clt-saas-ui`; 895 `@clv-factory-com`; 740 `@clv-factory` (legacy); 1195 `@clv-saas-sy` | `.npmrc`, `publishConfig` |
| Phát hành thư viện | **Changesets** + `changesets-gitlab`: MR "Version Packages" tự động → publish npm; `saas-protobuf` còn publish Maven (`gradle publish`) khi commit bắt đầu `Version Packages` | `saas-protobuf/.gitlab-ci.yml` |
| Git hooks | Husky 8: 15/18 repo chạy `lint:fix && format && lint && build && git add src`; `lint-staged.config.js` có nhưng không được gọi | `.husky/pre-commit` |
| Quản lý gói | Yarn v1 (`yarn.lock`); `saas-protobuf` có cả `package-lock.json` | |
| Chạy cục bộ | PM2 (`ecosystem.config.js`) và `start-all-services.ps1`: **chỉ Accounting/clt-com** (ngoài phạm vi); các service trong phạm vi đang bị comment; domain local `*.localhost.saas` (cần hosts file) | file ở thư mục gốc |
| Quy ước AI | `.cursor/rules/*.mdc` (Cursor); `.claude/settings.local.json` bật plugin `frontend-design` | Nằm ở **gốc workspace cục bộ**, không thuộc repo git nào → không chắc cả team dùng chung (xem `../01-contribution/AI_USAGE_ANALYSIS.md`) |

Cổng cục bộ [ĐX từ `.env.dev`]: portal 3000, com-fe 3001, mrp-fe 3004, wms-fe 3005, mes-fe 3006, lgs-fe 3007, sy-fe 4001; BFF com 9091, mrp 9094, wms 9095, `saas-bff` 9096; gRPC com 50051, mrp 50054, wms 50055, mes 50056, lgs 50057.

## 10. Quy ước code đang có hiệu lực (từ `.cursor/rules`)

- Hàm ≤ 20 dòng, lồng ≤ 2, ≤ 3 tham số, early return; tên domain cụ thể; **cấm `map{A}To{B}`** → dùng `{target}From{source}` hoặc `{source}To{target}`.
- FE chỉ UI/format nhẹ; BFF chỉ aggregation/shaping; service giữ domain + persistence.
- Không duplicate contract (GraphQL type, DTO, protobuf, enum); **được copy 100% code giữa repo độc lập**, divergence chấp nhận được.
- Không thêm/nâng package khi chưa duyệt. FE chỉ Tailwind (cấm inline style/styled-components; ngoại lệ icon Ant Design và override `.ant-table-*`).
- Message code cố định ở MRP FE (INSERT→`COM0067`, UPDATE→`COM0028`, DELETE→`COM0068`, chưa chọn→`COM0018`, export trước search→`MRP0009`, thất bại→`COM0141`).

Lưu ý: nhiều điều trên **bị chính code hiện hành vi phạm** (BFF chứa saga/domain logic; styled-components còn trong portal/LGS/WMS; `any` nhiều).

## 11. Khai báo nhưng không thấy dùng (không coi là công nghệ của dự án)

| Dependency | Repo | Bằng chứng |
|---|---|---|
| TypeORM + `pg` | `saas-mrp-bff`, `saas-bff`, `saas-wms-bff`, `COM/factory-com-bff` | `RepositoriesModule`/`TypeOrmModule` không được import ở module nào; entity trong BFF chỉ là template |
| `ioredis`, `socket.io`, `@faker-js/faker` | `saas-mrp-bff`, `saas-wms-bff`, nhiều repo khác | 0 usage ngoài file template |
| `@nestjs/graphql`, `@nestjs/apollo`, `@apollo/server`, `graphql`, `socket.io`, `sequelize`, `@faker-js/faker` | `saas-mes-domain`, `saas-lgs-service` (graphql/apollo/swagger/faker) | không import trong `src` |
| `@nestjs/swagger` | WMS service, LGS service, COM backend | không thấy dùng (service gRPC không có HTTP) |
| `@nestjs/passport` | `COM/factory-com-bff` | không thấy guard passport |
| `flowbite`, `flowbite-react`, `xlsx`, `lodash` | `saas-mrp-fe` | 0 file import |
| `antd` | `saas-lgs-fe` | 0 import trong `src` |
| `@graphql-codegen/*` | `saas-wms-fe` | script nói rõ dùng `scripts/gen-client-js.js` thay thế |
| `@nestjs/schedule` | `saas-mrp-service` | 0 `@Cron/@Interval/@Timeout` |
| Spring WebSocket | `WMS/mrp` | `ws.enable=false` |
| Oracle JDBC (`ojdbc8.jar`) | `WMS/mrp` | mapper dùng cú pháp PostgreSQL |

## 12. Không tìm thấy bằng chứng
Kafka, RabbitMQ, Elasticsearch, S3/MinIO, Sentry, Prometheus/Grafana (trừ Micrometer ở legacy Java), ELK, OpenTelemetry, Kubernetes/Helm/Swarm, Terraform, mTLS/service mesh, OAuth/OIDC. Việc chúng không xuất hiện trong repo **không chứng minh** chúng không tồn tại ngoài repo (ví dụ reverse proxy, backup, logging tập trung): xem câu hỏi Q3, Q6 trong `PROJECT_OVERVIEW.md`.
