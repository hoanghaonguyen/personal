# ARCHITECTURE_ANALYSIS — Kiến trúc nền tảng SaaS Factory

> Giai đoạn 00 — Ngữ cảnh dự án. Nhãn: **[ĐX]** đã xác minh (file/dòng/lệnh), **[GĐ]** giả định/suy luận. Ngày audit 2026-11-28.
> Đường dẫn tính từ `d:\HoangHao\CLV\SAAS_Internal\`. Chỉ đọc; không chạy ứng dụng.
> Số dòng là của working tree tại thời điểm audit và có thể lệch sau các commit mới. Nhánh checkout hiện tại: `feature/SAAS-sync-data-WMS-to-MES` (mrp-fe/bff/service, wms-bff/service, protobuf), `feature/SAAS-wms-outbound` (mes-fe), `feature/SAAS-fix-bugs-receiving-list` (wms-fe), còn lại `develop`.

## 1. Kiến trúc tổng thể

Kiến trúc 4 tầng, mỗi phân hệ (MRP/WMS/MES/LGS/COM) có chuỗi **FE → BFF (GraphQL) → service (gRPC) → PostgreSQL**; các tầng nối nhau bằng contract protobuf dùng chung.

```
                  Browser  (cookie `token` + `hcUserData` dùng chung root domain → SSO)
                     │
               saas-portal :3000  (login + launcher)
                     │ chuyển hướng
  ┌──────────┬───────┼─────────┬────────────┬────────────┐
 com-fe     mrp-fe  wms-fe    mes-fe       lgs-fe        sy-fe
 :3001      :3004   :3005     :3006        :3007         :4001
  │ GraphQL   │       │         └──── cùng NEXT_PUBLIC_BFF_URL ────┘
 com-bff    mrp-bff wms-bff            saas-bff (MES + LGS + COM + auth)
 :9091      :9094   :9095              :9096
  │ gRPC      │ gRPC (MRP, COM, MES, LGS, WMS)  │ gRPC
 com-backend  mrp-service  wms-service   mes-domain    lgs-service
 :50051       :50054       :50055        :50056        :50057
        └────────────── PostgreSQL (typeorm/pg, DB-per-tenant) ──────────────┘
   Redis pub/sub + socket.io: mes-domain → saas-bff → mes-fe (dashboard realtime)
   Contract: saas-protobuf (MRP/WMS/MES/LGS) + factory-com-protobuf (COM)
```

Bằng chứng: cổng và URL trong `*/env/.env.dev|.env.local` và `*/deployment/.gitlab-ci-*.yml`; số cổng gRPC mặc định trong code (`mrp.grpc.setup.ts`, `helpers/setup.ts`) [ĐX]. `saas-bff` phục vụ cả `saas-mes-fe` lẫn `saas-lgs-fe` (cùng `NEXT_PUBLIC_BFF_URL` trỏ `:9096`) [ĐX, `saas-bff/README.md:3`, `saas-bff/src/app.module.ts:4-19`].

**Hai ngoại lệ so với mô hình chuẩn:**
- **LGS không có BFF riêng**; resolver LGS nằm trong `saas-bff/src/presentations/logistics` (68 op).
- **BFF MRP và BFF WMS "gộp"**: `saas-mrp-bff/src/app.module.ts:7-35` và `saas-wms-bff` import thêm resolver/service MES, Logistics (và COM). `saas-wms-bff` có 188 op WMS nhưng còn nạp 121 op MES + 68 op Logistics copy từ `saas-bff` [ĐX].

## 2. Thành phần và trách nhiệm

| Thành phần | Trách nhiệm | Ghi chú |
|---|---|---|
| `saas-portal` | Đăng nhập, chọn hệ thống, set cookie SSO, profile, đa ngôn ngữ | App Router, Next 16. `proxy.ts` chỉ kiểm sự tồn tại cookie `hcUserData` (không verify). |
| `COM/factory-com-backend-service` | Danh tính toàn nền tảng: login, JWT RS256, user, company, **tạo tenant DB**, menu/role/button authority, ngôn ngữ, mã chung, upload file, API monitor, lưu trạng thái saga | gRPC thuần, không HTTP. |
| `COM/factory-com-bff` | BFF GraphQL cho COM: 63 operation; gọi `AuthService.VerifyToken` cho **mỗi request** | |
| `COM/factory-com-frontend` | Console quản trị: company, user, role, menu, button, authority | Next Pages Router. |
| `saas-mrp-fe/bff/service` | Hoạch định vật tư. BFF còn **điều phối saga** MRP→LGS/MES/WMS | Service: 303/342 rpc proto MRP. |
| `saas-wms-fe/bff/service` | Kho: nhận hàng, putaway, tồn kho, xuất, đối soát, PDA. BFF điều phối saga WMS→MRP→MES | Service ~168 `@GrpcMethod`. |
| `saas-mes-fe`, `saas-bff`, `saas-mes-domain` | Điều hành xưởng: line, CO planning, PDA, inbound/outbound sản phẩm, WMS outbound vật tư | `saas-bff` là gateway chung MES+LGS+COM. Master data MES (material/category/product/customer) **chỉ proxy sang MRP** (`MRP_GRPC_ENDPOINT`). |
| `saas-lgs-fe`, `saas-lgs-service` | Logistics xuất/nhập khẩu: booking, hải quan, shipment plan, BOM consume/update, payment | Handler saga MRP→LGS ở LGS. |
| `saas-protobuf` | Contract gRPC MRP/WMS/MES/LGS (254 file `.proto`), sinh TS (ts-proto/Nest) và Java; chứa cả `RedisService` pub/sub | Publish npm + Maven (registry GitLab). |
| `COM/factory-com-protobuf` | Contract gRPC của COM | Local chậm 23 commit so với origin. |
| `saas-common-ui` | Thư viện React/Tailwind dùng chung + site demo | Local chậm 78 commit (0.1.13 vs 0.1.38 đang dùng). |
| `SEOYOUNG/*` | Fork của `saas-bff`, `saas-mes-fe`, `saas-mes-domain`, `saas-protobuf` + `saas-sy-api` (REST public API hub, 45 controller) | Xem 5.4. |

## 3. Giao tiếp giữa các thành phần

| Kênh | Chi tiết | Bằng chứng |
|---|---|---|
| FE → BFF | GraphQL qua Apollo Client, header `apollo-require-preflight` (CSRF). Token Bearer đọc từ cookie `token` (JS đọc được) | `saas-mrp-fe/src/graphql/client.ts:27-41`; `saas-mes-fe/src/graphql/client.ts:25-45` [ĐX] |
| FE → BFF (REST) | Chỉ còn upload (và vài trang legacy) qua `rest/api/...`; MRP-FE upload ảnh gọi REST không có ở BFF | `saas-mrp-fe/src/utils/upload.ts:60` [ĐX]; hệ quả runtime [GĐ] |
| BFF → service | **gRPC** (`@nestjs/microservices`, Transport.GRPC), plaintext (không cấu hình credentials/TLS) | `saas-mrp-bff/src/domains/mrp/grpc/mrp.grpc.setup.ts`; `saas-mes-domain/src/helpers/setup.ts` [ĐX] |
| Metadata gRPC | BFF tự gắn `authorization: Bearer <JWT user>` + `x-service-token` (= `INTERNAL_SERVICE_TOKEN`) vào **mọi** lời gọi gRPC bằng cách **monkey-patch `ClientGrpc.prototype.getService`** | `saas-mrp-bff/src/app.module.ts:80-115`; `saas-bff/src/app.module.ts:60-98`; `auto-metadata-grpc-client.factory.ts:25-45` [ĐX] |
| WMS BFF thêm | Header `x-wh-cd` suy ra từ `?whsId=` trên URL GraphQL (gọi MRP `MdmWarehouse.getById`) | `saas-wms-bff/src/infrastructure/interceptors/graphql-context.interceptor.ts` [ĐX] |
| Service ↔ service | gRPC: WMS→MRP, MES→MRP, MES→LGS, LGS→MRP, LGS→MES, MRP→WMS. Có timeout mặc định 10s qua `createServiceTokenGrpcClient` | `with-service-token.factory.ts` (mes-domain, lgs-service, wms-service) [ĐX] |
| Realtime | `mes-domain` publish Redis (`REDIS_CHANNEL_MES_LINE_MONITORING`) → `saas-bff` subscribe → socket.io → `mes-fe` (`mes.line-monitoring`) | `domain.line.service.ts:289-339`; `redis-propagator.service.ts:33-62`; `useWebsocket.tsx` [ĐX] |
| Message broker | **Không có** Kafka/RabbitMQ. Redis chỉ ở MES/`saas-bff` | `package.json`, `env/*` của các repo [ĐX] |
| Dữ liệu | **WMS đọc trực tiếp bảng `mrp_*` trong cùng schema tenant** (SQL tay), song song với gRPC | `saas-wms-service/src/domains/stk/delivery/delivery.repository.ts:118-124, 363-433` [ĐX] |
| SSO | `saas-portal` ghi cookie `token`/`hcUserData` với `domain=NEXT_PUBLIC_ROOT_DOMAIN`, rồi gọi XHR `withCredentials` tới các FE con để đồng bộ cookie | `saas-portal/src/app/login/page.tsx:262-291`; `libs/set-cors-cookie.client.lib.ts` [ĐX] |

## 4. Mẫu kiến trúc và mẫu thiết kế

| Mẫu | Nơi áp dụng | Bằng chứng |
|---|---|---|
| **BFF (GraphQL code-first)** | `*-bff`: resolver + `*.recipe.ts` (ObjectType/Input), DataLoader cho field resolver | `saas-mrp-bff/src/presentations/mrp/resolvers/**` [ĐX] |
| **Service gRPC thuần, 3 lớp** | `controller (@GrpcMethod) → service (chuyển tiếp 1-1) → repository (SQL)` | `saas-mrp-service/src/domains/mgt/cust-order/*`; `saas-wms-service/src/domains/*` [ĐX] |
| **Use-case bọc gRPC client** | BFF: `BaseGrpcUsecase`, service interface mỏng, 1 `*.grpc.setup.ts` mỗi usecase (WMS BFF có 96 file) | `saas-mrp-bff/src/domains/mrp/usecases/**` [ĐX] |
| **Database-per-tenant + schema** | `TenantDataSourceManager` (LRU 30 tenant, TTL 10 phút, pool `max: 3`), `SET search_path TO <coCd>, public` | `saas-mrp-service/src/infrastructure/tenant/tenant-datasource.manager.ts:10-11,49-50,56` [ĐX] |
| **Một transaction cho mỗi RPC** | `UserContextInterceptor` mở `QueryRunner` + `startTransaction`, lưu `manager` trong `AsyncLocalStorage`; repository lấy qua `getManager()`; commit khi handler xong, rollback nếu lỗi | `saas-mrp-service/.../user-context.interceptor.ts:71-97`; `saas-mes-domain/.../user-context.interceptor.ts:66-125` [ĐX] |
| **Saga điều phối ở BFF** | `SagaRunner` (start → step → compensate ngược, heartbeat 5s); trạng thái lưu ở COM (`com_saga`, `com_saga_step`) qua gRPC `CommonSagaService`; envelope `SagaContext/SagaResponse` + `tx_ref` | `saas-wms-bff/src/common/saga/*`; `saas-protobuf/src/app/base/saga/v1/saga_context.proto` [ĐX] |
| **Idempotency phía nhận saga** | LGS: `lgs_saga_log` unique `(sagaId, step, direction)`; forward trả cache nếu đã COMPLETED; compensate khôi phục từ snapshot | `saas-lgs-service/.../saga-integration/customer-order/customer-order.service.ts:39-61,95-107` [ĐX] |
| **Fire-and-log** | Gọi MES/WMS/LGS bọc `ApiLogClient.fireAndLog`; lỗi chỉ ghi vào `com_api` | `saas-wms-bff/src/common/api-log/api-log.client.ts:54-68` [ĐX] |
| **Contract-first** | Proto trong `saas-protobuf` → sinh code TS/Java → publish package | `buf.gen.yaml`, `.gitlab-ci.yml` [ĐX] |
| **Guard toàn cục + `@Public()`** | `GraphQLAuthGuard`, `HttpAuthGuard`, `MESPermissionGuard`; service: `GrpcJwtGuard` | `saas-mrp-bff/src/app.module.ts:62-73` [ĐX] |
| **Port SQL từ MyBatis XML** | Service mới viết lại SQL tay từ mapper legacy, có comment đối chiếu ("Ported from legacy POPlanningMapper.xml#getListPoPlanning") | `saas-mrp-service/.../po-planning.repository.ts:54`; `inbound.repository.ts:244` [ĐX] |
| **Page 3-file ở FE MRP** | `page.tsx` + `useService.ts` + `<Entity>Modal.tsx` | `.cursor/rules/design.md`; 34/70 trang có `useService.ts` [ĐX] |
| **Atomic Design ở MES-FE** | `presentation/{atoms,molecules,organisms,templates}` | `saas-mes-fe/src/presentation` [ĐX] |

## 5. Quyết định kỹ thuật quan trọng (có bằng chứng)

### 5.1 Tách monolith Java thành FE → BFF → service gRPC
- Legacy: Java 8, Spring Boot 2.4.1 (MRP) / 2.5.5 (WMS), MyBatis (MRP: 144 XML, 726 statement; WMS: 90 mapper), PostgreSQL, Webix 7 (MRP) / CRA (WMS), 1 DB phân tách bằng cột `co_cd` [ĐX `WMS/mrp/build.gradle`, `WMS/wms/server/build.gradle`].
- Mới: NestJS 10 + Next.js 16. Rewrite thực hiện **trong một commit** cho mỗi service (`13697d7da` MRP, `b0e5f53f` WMS ngày 2026-04-22), sau đó BFF/FE viết lại ngày 2026-05-02 [ĐX].
- Hệ quả: bảng `wms_*`/`mrp_*` giữ nguyên tên và cột; logic port SQL tay, **không có công cụ kiểm tra parity** và không có test. Nhiều khác biệt hành vi so với legacy đã được xác minh (mục 7.2).

### 5.2 Database-per-tenant thay cho cột `co_cd`
- Mốc: 2025-12-24 schema-per-request, 2026-02-23 "Tenant per Database" (MES) [ĐX].
- Cơ chế: `usrCoCd` từ JWT → regex `^[a-z0-9_]+$` → DataSource riêng `saas_<tenant>` / schema `<tenant>` [ĐX].
- Ngoại lệ: CLV/CLT → schema `public` (COM), `SY` → `iz_main`/`saas_sy` (COM: `shared/helper.ts`, `tenant-datasource.manager.ts`). `schema.util.ts` của MES/LGS có ánh xạ tương tự nhưng interceptor **không dùng** → hai quy ước song song [ĐX].
- Cột `co_cd` vẫn còn trong mọi bảng; một số repo vẫn nhận `coCd` từ client (MES, LGS) và lọc SQL theo giá trị này, không đối chiếu với JWT (vô hại nếu DB đã tách tenant, nhưng không nhất quán) [ĐX về việc thiếu đối chiếu; ảnh hưởng thực tế GĐ].
- Tenant mới được tạo bằng `CREATE DATABASE saas_<schema> TEMPLATE "$DB_TEMPLATE"` rồi `ALTER SCHEMA saas RENAME TO <schema>`, ngay trong luồng `updateMenuByCompany` (`factory-com-backend-service/src/module/companies/company.service.ts:429-452`) [ĐX]. Cơ chế template cũ (`companies/templates/*`, ~2.900 dòng SQL) đã bị comment [ĐX].

### 5.3 JWT RS256 do COM ký, verify ở hai tầng
- BFF verify bằng `JWT_PUBLIC_KEY` (`jwt-auth.service.ts:16`), service verify lại (`grpc-jwt.guard.ts:60`) [ĐX]. Token có `usrId, usrNm, usrEml, roles, allowedUrls, usrCoCd, coNm`; hết hạn **300 ngày**, không refresh/revoke, `Logout` rpc ném `Method not implemented` (`grpc-auth.controller.ts:53`) [ĐX].
- `x-service-token` là đường thay thế cho JWT ở guard; nhưng interceptor vẫn đòi `usrCoCd` từ JWT → đường "chỉ service token" hiện không chạy được (`Invalid tenant id`) [ĐX code, GĐ runtime].

### 5.4 SEOYOUNG là fork, không phải bản sao dùng chung
- Root commit trùng hash: `saas-sy-bff`/`saas-sy-api` = `a60ca93d` (= `saas-bff`); `saas-sy-fe` = `81bc7eb9` (= `saas-mes-fe`); `saas-sy-service` = `ef545a00` (= `saas-mes-domain`); `saas-sy-protobuf` = `f0a05b73` (= `saas-protobuf`) [ĐX, tôi đối chiếu].
- Tách khoảng 2026-02-23 → 03-08; commit riêng đầu tiên 2026-03-16; chỉ khoảng 28–33 commit riêng ở bff/service [ĐX theo agent].
- Phụ thuộc thêm COM (`factory-com-protobuf` 0.8.64), protobuf riêng `@clv-saas-sy/saas-sy-protobuf`; pipeline riêng (`sy-uat`).
- Đây là ví dụ của chính sách "copy 100% giữa repo" ghi trong `.cursor/rules/saas-monorepo-boundaries.mdc`: rủi ro phân kỳ hành vi.

### 5.5 Chính sách "controlled duplication"
- Lớp MES của BFF bị nhân bản phân kỳ sang `saas-wms-bff` và `saas-mrp-bff` (số dòng `diff` khác nhau: `presentations/mes` so với wms-bff 86, so với mrp-bff 23) [ĐX theo agent MES].
- Hệ quả quan sát được: BFF MRP/WMS mang theo dependency và code không dùng (TypeORM module, ioredis, socket.io, faker) và bề mặt API thừa.

## 6. Cấu trúc codebase và điểm vào

### 6.1 Điểm vào theo tầng

| Tầng | Điểm vào | Ghi chú |
|---|---|---|
| BFF (Nest) | `src/main.ts` (prefix REST `rest`, cookie-parser, body 50MB, CORS theo `CORS_ALLOWED_ORIGINS`, ValidationPipe, `GraphQLContextInterceptor`) → `src/app.module.ts` | Cổng mặc định MRP 9094, WMS 9095, `saas-bff` 9095/9096, COM 9091. Schema `graphql.schema.gql` sinh runtime (bị `.gitignore` ở MRP; commit trong `saas-bff`, `saas-wms-bff`). |
| Service (Nest gRPC) | `src/main.ts` → `NestFactory.createMicroservice` + `src/helpers/setup.ts` (khai báo thủ công các package/proto) | Global: `GrpcJwtGuard`, `UserContextInterceptor`, `GrpcResponseInterceptor` (tự bọc `{items}`/`{result}`). Cổng MRP 50054 (`.env`) / 50056 (code default), WMS 50055, MES 50056, LGS 50057, COM 50051. |
| FE Next (App Router) | `src/app/layout.tsx`, `src/app/(dashboard)/layout.tsx`, `src/proxy.ts` (Next 16, thay middleware) | `proxy.ts` chỉ kiểm sự tồn tại cookie `hcUserData`. |
| FE WMS (CRA) | `src/index.js` → `routes/AuthRoute.jsx` + `WarehouseProvider` → `routes/route.jsx` | Cookie `current_whs_id` quyết định `?whsId=`. |
| FE COM | `src/pages/_app.tsx`, `src/middleware.ts` | Pages Router. |

Lưu ý: mặc định cổng MRP service trong code (`PORT||50056`) trùng cổng MES (50056); `.env` dùng 50054 → cần lấy từ biến môi trường [ĐX `saas-mrp-service/src/helpers/setup.ts`, `.env.dev`].

### 6.2 Vai trò thư mục chính (mẫu chung cho service/BFF Nest)

| Thư mục | Trách nhiệm |
|---|---|
| `src/domains/<nhóm>/<tính năng>/` | Service: `*.controller.ts` (`@GrpcMethod`), `*.service.ts`, `*.repository.ts` |
| `src/entities/` (hoặc `infrastructure/postgresql/entities`) | Entity TypeORM chỉ ánh xạ cột (không quan hệ, không index ở MRP/WMS) |
| `src/infrastructure/{tenant,guards,interceptors,configuration,grpc}` | Tenant DataSource, JWT guard, user-context, cấu hình |
| `src/presentations/<phân hệ>/resolvers/**` (BFF) | Resolver GraphQL + recipe (type/input) |
| `src/domains/<phân hệ>/{usecases,services}` (BFF) | Client gRPC bọc |
| `src/common/{saga,api-log}` (BFF) | Saga runner/recovery, nhật ký gọi API ngoài |
| `deployment/` | `Dockerfile.{dev,prod}`, `.gitlab-ci-{dev,uat}.yml`, `env/.env.template` |

### 6.3 Thư mục chính theo repo

| Repo | Thư mục/điểm đáng chú ý |
|---|---|
| `saas-mrp-service` | `domains/{adm,common,connectServices,feature-public,integration,mgt,public-apis,report,root-services,stk,ui-report,wms}`: 89 controller, 312 `@GrpcMethod`, 95 repository, ~22,6k dòng trong `domains`; 44 entity |
| `saas-mrp-bff` | `presentations/mrp/resolvers/{com,common,company,menu,mgt,stk,public,ui-report}`: 106 resolver (164 Query + 123 Mutation); `domains/{mrp,mes,logistics,lgs-integration,wms-integration,mes-integration}`; `common/saga` |
| `saas-mrp-fe` | `src/app/(dashboard)/{admin,consumption,contract,customer-order,delivery,management,monitoring,product-bom,purchasing,system}` + legacy `stock/*`, `report/*`; `src/graphql/client.graphql` (202 op) |
| `saas-wms-service` | `domains/{adm,common,mgt,stk,supplier,mrp,mobile,schedules,report,integration}` + `connectServices/{mrp,mes}`; 25 entity |
| `saas-wms-bff` | `presentations/{wms,mes,logistics,auth,com}`; `wms-mobile.operations.graphql` (323 dòng, cho PDA) |
| `saas-wms-fe` | `src/{pages,components,api,graphql,redux,context,routes}` |
| `saas-mes-domain` | `domains/<~30 module>`, `connectServices/{mrp,logistic}`, `infrastructure/{tenant,guards,interceptors,postgresql}`; `proto/app/mes/integration/v1/*.proto` cục bộ |
| `saas-bff` | `presentations/{mes,logistics,com,auth}`; `utils/permission/mes-permission-map.ts` (74 key) |
| `saas-mes-fe` | `src/app/(dashboard)` (32 `page.tsx`), `src/presentation` (atomic design), `src/stores` (zustand), `__mocks__` |
| `saas-lgs-service` | `domains/{import,export}`, `connectSevices/{mes,mrp}` (tên sai chính tả trong code), `saga-integration/{customer-order,purchasing-order}` |
| `saas-lgs-fe` | `src/app/(home)/{import,export}` (route group `(home)`), `graphql/client.graphql` (68 op) |

## 7. Luồng thực thi quan trọng đã trace

### 7.1 Xuất kho Web (WMS Outbound "saveDelivery") — **luồng mới khác luồng trong `chat-trace-outbound-api.md`**

**Luồng mới [ĐX]** (`saas-wms-bff/src/presentations/wms/resolvers/stk/delivery/delivery.resolver.ts`):
1. FE `pages/stock/outbound/STK-DLR-LST/DeliveryDetailForm.jsx:244` → mutation `WmsDeliverySaveDocument` (kho lấy từ cookie `current_whs_id`).
2. BFF `saveDelivery` (`:116`): `validateDeliveryItems` (trùng mtrlSeq, pick > locQty) → gọi service `DeliveryService.SaveDelivery`.
3. Service `delivery.repository.ts:78-136 persistPickUpItems`: trong 1 `manager.transaction`: trừ `wms_invt.qty_no`, cộng `wms_de_ord.ttl_qty_no`, insert `wms_mtrl_ob`, tách `wms_invt_dtl`, cập nhật `wms_de_ord.sts_cd`, ghi `wms_ob_his`. **WMS commit trước.**
4. BFF chạy saga `WMS_WEB_OUTBOUND` với 3 step (tôi đã đối chiếu tên step tại `delivery.resolver.ts:171,183,211,241`):
   - `WMS_WEB_OUTBOUND_SAVE` — compensate: `mobileService.revertOutbound` (xoá cứng).
   - `MRP_VALIDATE_OUTBOUND` — gọi MRP `validateDataOutAcc`; compensate là no-op.
   - `MRP_UPDATE_OUTBOUND` — gọi MRP `updateAccOutBound`; compensate: `revertAccOutBound`.
5. Nếu saga COMPLETED: BFF gọi MES `callMesCreateWarehouseOutbound` bằng `apiLog.fireAndLog` (`:272`) — lỗi bị nuốt, **không lọc tenant SAMBU** ở BFF.

**Luồng legacy (Java) [ĐX theo agent WMS]:** `saveDelivery` `@Transactional` (`DeliveryServiceImpl.java:140`) → validate MRP (`:308`, REST + cookie phiên theo tenant `PublicApiCookie`) → ghi WMS → `updateActOutbound` (`:428`) cùng 1 transaction DB, lỗi thì `setRollbackOnly`. MRP legacy sau đó (chỉ tenant `SAMBU`) gọi MES `createWarehouseOutbound`, không kiểm tra kết quả.

**Khác biệt chính:** thứ tự đảo ngược (validate sau khi ghi), bù trừ bằng xoá cứng thay vì rollback DB, orchestration chuyển từ service sang BFF, REST+cookie thay bằng gRPC. Vết còn lại: `revertOutbound` không xoá dòng `wms_invt_dtl` mới tách [GĐ]. Saga recovery chỉ `markFailed` (`saga.recovery.ts:61-66`) [ĐX].

### 7.2 Khác biệt nghiệp vụ MRP so với legacy [ĐX theo agent MRP]
| Hạng mục | Legacy | Mới |
|---|---|---|
| `updateAccOutBound` | 7 bước: ghi `mrp_invt_ded_his`, `mrp_invt_his`, nhánh `moveAvailableFromDedicate`, `ADV_QTY`, MES (SAMBU) | Chỉ UPDATE `mrp_de_wo.act_qty`, `mrp_invt.bkg_qty`, `mrp_invt_ded_dtl.out_qty` và INSERT `mrp_ob`/`mrp_ob_dtl`; thiếu lịch sử, thiếu move-available, thiếu MES (`delivery-request.repository.ts:296-370`) |
| `validateDataOutAcc` | 5 điều kiện lỗi | 2 điều kiện (`:236-290`) |
| `custOrdSearch` | JOIN `ADM_COM_CD` để lấy tên trạng thái; `round(SUM(ttl_amt),2)` | `statusName = ord.sts_cd` (mã thô); `SUM(qty_no*ut_price)` (`cust-order.repository.ts:83-185`) |

Cần xác nhận với nghiệp vụ trước khi cho tenant dùng luồng WMS→MRP mới (Q7).

### 7.3 Lưu Customer Order + đồng bộ MES/LGS (MRP)
FE `customer-order/MGT-ORD-01/useService.ts:154,171` → BFF `cust-order.resolver.ts:104 saveCustOrd` (lưu MRP, rồi đồng bộ MES `createCustomerOrderDetail/deleteCustomerOrderDetail` bằng `fireAndLog`) và `:239 custOrdUpdateStatus` (saga `CO_UPDATE_STATUS`: `MRP_UPDATE_STATUS` → `LGS_PUSH_CO`; MES sync fire-and-log khi APPROVED) → service `cust-order.repository.ts:288 doPostSaveCustOrd` (mode `'1'` = insert), `:521 updateStatus` (các gate: trùng giá BOM, trạng thái sản phẩm, số lượng đặt/giao, kho đang hoạt động; ghi `mrp_invt_ded_dtl` khi MRP duyệt) [ĐX].

### 7.4 PDA → dashboard thời gian thực (MES)
PDA gọi `mobileLogin` hoặc `POST /rest/api/auth/mobile/login` → mutation `createPDAHist` (`pdahist.resolver.ts:33`; FE web không dùng) → domain `domain.pdahist.service.ts:100 create` → `lineService.sendingRealtimeLineMonitoring` (`domain.line.service.ts:289-339`) → Redis publish (chỉ khi `ENABLE_REDIS==='true'`) → BFF `redis-propagator.service.ts:33-62` → socket.io theo `coCd` → FE `mes.line-monitoring`. Payload realtime luôn mang `coCd: 'SAMBU'` (`saas-mes-domain/src/utils/socket.util.ts:1-4`) nên chỉ socket của SAMBU nhận [ĐX].

### 7.5 Tìm kiếm Customer Order (mẫu luồng đọc)
FE `MGT-ORD-02/useService.ts:57` → BFF `cust-order.resolver.ts:92-103` (`coCd: user.usrCoCd` ghi đè giá trị FE) → usecase gRPC `...cust-order.service.ts:83-89` → service `cust-order.controller.ts:10-13` (`@GrpcMethod('CustOrderService','Search')`) → `cust-order.repository.ts:83` (QueryBuilder trên `mrp_cust_ord` LEFT JOIN `mrp_cust`, `mrp_cust_ord_dtl`, `UPPER(co_cd)=UPPER(:coCd)`, `coCd = getCurrentCoCd()` từ JWT) [ĐX].

### 7.6 Đăng nhập và cấp tenant (COM)
- Login: FE `login/page.tsx:218-257` → `getCompanyCodeByUserId` (theo domain email) → `login(coCd)` → COM BFF `AuthsResolver.login` → gRPC `AuthService.Login` → `TenantSchemaInterceptor` chọn schema → `AuthService.login` (bcrypt) → JWT.
- Cấp tenant: `updateMenuByCompany` → `genDBForNewCompany` → `autoCreateRoleForCompany` → `autoUpdateMenuForRole` → `autoAddRoleButtons` (`grpc-access-role.controller.ts:80-125`). Tenant được tạo như **tác dụng phụ** của việc gán menu; chưa có luồng "tạo tenant" tường minh [ĐX].

## 8. Phân tích cơ sở dữ liệu

| Hạng mục | Nội dung |
|---|---|
| Engine | PostgreSQL (`pg` 8.x), TypeORM 0.3.x. `synchronize:false` ở mọi nơi. |
| ORM vs raw SQL | MRP service: 200 `.query(` + 189 `createQueryBuilder`, 23 `getRepository`, 0 `manager.find*` → ~99% SQL tường minh. WMS service: 231 `.query(`, 57 `createQueryBuilder`. MES domain: 117 QueryBuilder, 17 raw. LGS: 58 QueryBuilder, 79 raw. |
| Entity MRP (44) | `adm_sys_cfg`, `mdm_whs`, `mrp_*`: `cate, mtrl, smlr_mtrl, cust, cust_mtrl, cust_api, cust_dtl_api, prod, bom, bom_dtl, bom_his, bom_dtl_his, attr, attr_val, cust_ord(+dtl,his,dtl_his,dest), pur_ord(+dtl,his,dtl_his), ib(+dtl), ob(+dtl), de_wo, invt, invt_his, invt_adj_his, invt_ded_dtl, invt_ded_his, wt_zn(+his,ded), zn, aud, pay, duplicate_data` |
| Entity WMS (25) | `wms_aud, cmdt, cust, de_ord, ib_his, invt, invt_dtl, invt_dtl_his, invt_dtl_rpt, invt_his, invt_rpt, invt_rqst, invt_rqst_dtl, loc, loc_tp, mtrl_dtl, mtrl_ib, mtrl_ob, mtrl_rtn, ob_his, rcv_ord, stk, stk_his, token, zn` |
| Entity MES (~25) | `mes_line, empe, line_map(+rpt), pic, line_pic_his, line_pln, line_hol, cust_ord_dtl, cust_ord_dest, cust_ord_pln, pda_his, bx, bom(+dtl,his), ib_prod, ob_prod(+dtl), wh_ob(+dtl)`, `com_api`… (26 hằng `TABLE_*` ở `entities/constants.ts:3-30`) |
| Entity LGS (14) | `lgs_imp, imp_bkg, imp_bkg_dtl, exp_bkg, exp_bkg_dtl, exp_bkg_his, exp_bkg_cstms, cust_ord, exp_bkg_pln, bom_csm, pay, pay_dtl, mrp_cate_info_mig, lgs_saga_log` |
| Entity COM (24 file) | `com_co, com_usr, com_role, com_usr_role, com_mnu, com_btn, com_mnu_btn, com_acc_mnu, com_acc_role, com_acc_role_btn, com_cd, com_cnt, com_lng*, com_api, com_sys_cfg, com_upld_file, com_saga, com_saga_step` |
| Khóa chính | MRP: composite `(co_cd, ...)` (87 `@PrimaryColumn` + 11 `@PrimaryGeneratedColumn`). `mrp_cust_ord_dtl` không khai báo PK trong DDL mẫu (`my_doc/ddl_xoilac_mrp.txt`). |
| Quan hệ / ràng buộc | MRP và WMS: **0** `@ManyToOne/@OneToMany/@Index`; mọi JOIN viết tay (`UPPER(a.co_cd)=UPPER(b.co_cd) AND ...`). MES: 10 `@Unique`, 26 quan hệ, 0 `@Index`. LGS: ít quan hệ (~7 entity), `lgs_saga_log` có unique + index. COM: có quan hệ ManyToOne/OneToMany. |
| Migration | MRP/WMS/MES/LGS: **không có** (thư mục không tồn tại; script `migration:*`/`dbm:*` trỏ vào đường dẫn không có). MES đã xoá migration ở commit "Saga Pattern MES" 2026-05-04. COM: 7 migration, chỉ cho SEOYOUNG/SAMBU. |
| Quy ước tên | Bảng/cột viết tắt kiểu legacy (`mrp_cust_ord_dtl`, `ord_qty`, `ttl_ib_qty`), `SnakeNamingStrategy` ở WMS/LGS/COM |
| Pool | `extra.max = 3` mỗi tenant; LRU 30 tenant, TTL 10 phút, `disposeAfter` destroy; transaction giữ connection suốt RPC |
| Phân trang | MRP service không phân trang phía server (list trả toàn bộ); FE phân trang client-side (`MrpTable.tsx:104`) |
| Điểm đáng chú ý | WMS đọc trực tiếp `mrp_*` trong cùng schema tenant; nối chuỗi SQL chỉ ở `SET search_path` (đã qua regex) và vài câu raw ở MES/LGS (`domain.outbound.service.ts:376-391`); sinh số chứng từ `MAX+1` không khoá (`obNo` MES, khoá chứng từ WMS) |

Mức độ phủ DDL: chỉ có DDL một phần cho tenant demo `xoilac` (12 bảng) trong `my_doc`. **Không có DDL đầy đủ ở bất kỳ repo nào**; DB tenant do template/DBA quản lý (Q4).

## 9. Xác thực, phân quyền, đa tenant

| Tầng | Cơ chế | Điểm yếu đã xác minh |
|---|---|---|
| Portal/FE | Cookie `token` + `hcUserData` (JS ghi, `secure:false`, `httpOnly:false`); `proxy.ts` chỉ kiểm sự tồn tại cookie | Mật khẩu plaintext trong `localStorage` khi "remember me" (`saas-portal/.../login/page.tsx:317-318`); `localStorage.setItem('lang111', token)` (`:116`); `console.log` token ở `saas-mes-fe/.../client.ts:36` và `saas-lgs-fe/.../client.ts:34`; fallback `co_cd:'SAMBU'` ở `userHelper.ts:30` |
| BFF | JWT RS256 (`GraphQLAuthGuard`), `MESPermissionGuard` kiểm `checkUserPermission` của COM qua header `x-menu-url`/`x-button-code` do **client** gửi | **Fail-open**: `if (!rule) return true`. 46/119 op MES không có rule (31 mutation); 0/287 op MRP; 0 op WMS; Logistics/COM/Auth không có rule. Guard đăng ký kép (global + `@UseGuards`) → 2 lần gọi COM/permission-check mỗi op MES |
| COM BFF | `AuthGuard` gọi `VerifyToken` mỗi request; `PermissionGuard` với `PermissionMap` ~12 mục | Mặc định cho phép; `url` lấy từ args hoặc header client |
| Service | `GrpcJwtGuard` (JWT hoặc `x-service-token`), `UserContextInterceptor` | Đường service-token không kèm JWT bị từ chối ở interceptor; nếu JWT sai nhưng service token đúng thì `extractUserContext(..., false)` chỉ decode, không verify |
| COM backend | `TenantSchemaInterceptor` chọn tenant theo thứ tự metadata `usrcocd` → JWT → domain email | Ưu tiên metadata `usrcocd` hơn JWT; JWT 300 ngày không revoke; `Logout` chưa implement |
| WebSocket (MES) | `socket-state.adapter.ts:34-40` lấy `userId`, `coCd` từ `handshake.auth`, **không verify JWT** | FE gửi `userId:'master'` (`useWebsocket.tsx:41`); `console.log` toàn bộ handshake |
| gRPC | Plaintext, không TLS/mTLS trong cấu hình | [ĐX code; có mTLS ngoài repo hay không là Q mở] |
| CORS | Hai lớp cấu hình (main.ts và GraphQL module) với `origin:true` | Cái nào có hiệu lực: chưa xác định (GĐ) |

## 10. Triển khai và vận hành

- **CI/CD:** GitLab CI, stage `build → deploy → clean`; build image trên MR vào `develop`/`uat`, deploy bằng `docker run` trực tiếp trên host runner (tag `saas-be-*`, `saas-fe-*`); `--memory=2g --cpus=1.0 --restart always`. Không có K8s/Helm/Swarm/PM2 trong pipeline [ĐX].
- **Môi trường:** `dev` (nhánh `develop`), `uat` (nhánh `uat`), `sy-uat` (portal/COM/SEOYOUNG). **Không có `prod`**: include `.gitlab-ci-production.yml` bị comment (tôi đã xác minh ở `saas-mrp-service`, `saas-wms-service`, `saas-mes-domain`); `Dockerfile.prod` thực tế dùng cho UAT [ĐX].
- **Tag image:** dev `develop-${CI_COMMIT_SHA}` (build ở MR event, deploy ở push event → có thể lệch SHA nếu merge không fast-forward [GĐ]); UAT dùng tag trôi `uat` (không bất biến).
- **FE:** biến môi trường được "bake" lúc build (`envsubst`), đổi URL phải build lại image.
- **Job `cleanup-dev`:** `docker system prune -a --volumes -f` trên runner dev [ĐX].
- **Lưu file:** filesystem local; chỉ COM backend mount volume `/data/factory-com-storage-<env>`; MRP/WMS không mount [ĐX].
- **Không thấy** Sentry/Prometheus/ELK/OpenTelemetry/Kafka/RabbitMQ trong env/dependency đã quét [ĐX]. Healthcheck HTTP (`wget`) ở `Dockerfile.prod` cho service gRPC thuần có thể luôn thất bại [GĐ].
- **Pre-commit (Husky):** 15/18 repo chạy `lint:fix && format && lint && build && git add src`; `lint-staged.config.js` tồn tại nhưng không được gọi [ĐX].

## 11. Rủi ro kiến trúc và nợ kỹ thuật (xếp theo ưu tiên)

| # | Mức | Vấn đề | Bằng chứng |
|---|---|---|---|
| 1 | Cao | Phân quyền server-side fail-open; MRP/WMS/LGS/COM chỉ có xác thực | mục 9 |
| 2 | Cao | Không có test thật cho MRP/WMS; CI không chạy lint/test/tsc; FE MRP bỏ qua lỗi build; TS lỏng (`strictNullChecks:false`) | `next.config.mjs:9`; `tsconfig.json` BFF/service |
| 3 | Cao | Không có DDL/migration trong repo cho DB tenant; tenant tạo từ template ngoài repo | mục 8 |
| 4 | Cao | Secret trong git/image: `.npmrc` token literal (COM backend + BFF track trong git); PAT nằm trong layer image (`saas-common-ui/Dockerfile`, Dockerfile dev); `cat .env` trong log CI portal; env được track | `COM/factory-com-backend-service/.npmrc`, `COM/factory-com-bff/.npmrc`; `saas-common-ui/Dockerfile:5-6`; `saas-portal/deployment/.gitlab-ci-*.yml`; chi tiết `_evidence/notes-devops.md` §6 |
| 5 | Cao | Parity nghiệp vụ không đầy đủ với legacy (outbound actual, trạng thái CO, MES sync) | mục 7.2 |
| 6 | Cao (LGS) | 3 service export (`exportBooking.service.ts:128`, `exportBomConsume.service.ts:55`, `exportCustomerOrde.service.ts:45`) inject `EntityManager` mặc định (DB `DB_NAME`, không tenant) và gọi `.transaction()` → các bước confirm SKU/save BOM/upsert CO có thể chạy ngoài DB tenant [ĐX cấu trúc; GĐ ghi sai DB, cần đối chiếu DB thật] |
| 7 | Trung | Saga: recovery chỉ `markFailed`/log; MES/MRP/WMS inbound sync fire-and-log, không compensate; mobile inbound step MRP compensate là no-op | `saga.recovery.ts`; `mobile-receiving.resolver.ts:169-172` |
| 8 | Trung | Orchestration/domain logic ở BFF, trái rule biên giới trong `.cursor` | `cust-order.resolver.ts` (504 dòng), `purchasing.resolver.ts` |
| 9 | Trung | Pool `max:3`/tenant + transaction giữ connection suốt RPC (kể cả khi chờ gọi gRPC ngoài); LRU TTL có thể destroy DataSource đang dùng [GĐ về lru-cache 7] | `tenant-datasource.manager.ts:56-58` |
| 10 | Trung | Không phân trang phía server (MRP); N+1 theo item ở delivery request | `delivery-request.repository.ts:236-290,309-345` |
| 11 | Trung | Code chết/trùng: FE `stock/*`, `useMrpApi`, rewrites stale; service `report/*`, `public-apis/*` stub; BFF template TypeORM/redis/socket; WMS BFF 26 op ADM không có service; WMS service `connectServices/mes/` và `mrp-delivery-request/` untracked và không được import | `_evidence/notes-mrp.md` §2.5, §3.8, §4.5; `_evidence/notes-wms.md` §3.3, §4.4 |
| 12 | Trung | Phiên bản lệch giữa consumer (protobuf, common-ui, COM-protobuf); clone local lệch origin | `PROJECT_OVERVIEW.md` mục 5 (điểm 7); `_evidence/notes-platform.md` §0.3–0.4 |
| 13 | Trung | MES: cron lịch sử line-map không chạy (thiếu provider `DataSource`); `AuditSubscriber` không đăng ký; module `RepositoriesModule` không được import | `domain.linemaphist.service.ts:35,95` [ĐX code; GĐ runtime] |
| 14 | Trung | SEOYOUNG: resolver mới (spec/warehouse/BP) không có rule RBAC; `saas-sy-service` gọi LGS không gắn auth metadata [GĐ runtime]; 32 test import đường dẫn cũ nên gãy; `getSpecificationList` nuốt `QueryFailedError` | `saas-sy-bff/src/utils/permission/mes-permission.guard.ts`; `specification.repository.ts:~110` |
| 15 | Thấp | `any` nhiều (service MRP 738 chỗ); `console.*`; sai chính tả tên thư mục (`connectSevices`, `lsg-exp`, `exportCustomerOrde`, `inbount`); `.nvmrc` v18 trong khi Next 16 cần Node ≥ 20.9 | grep |

## 12. Câu hỏi còn mở liên quan kiến trúc
Xem `PROJECT_OVERVIEW.md` mục 8 (Q3–Q14). Riêng kiến trúc: BFF nào gọi `VerifyToken` của COM (ngoài COM-BFF)? Scheduler cho saga recovery nằm ở đâu? Có mTLS/service mesh trước gRPC không? Hai cấu hình CORS cái nào có hiệu lực?
