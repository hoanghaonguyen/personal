# Technical audit - DevOps / CI-CD / triển khai xuyên repo + thư mục legacy

Phạm vi: `d:\HoangHao\CLV\SAAS_Internal\` (không gồm Accounting, clt-com, infoplus_accounting). Chỉ đọc, không sửa source.
Nhãn: **[ĐX]** = Đã xác minh (kèm file), **[GĐ]** = Giả định/suy luận. Không chép secret: chỉ ghi tên biến / có-không.

---------------------------------------------------------------------
## 0. Tóm tắt điều quan trọng

1. Workspace gốc **không phải git repo** (multi-repo, mỗi thư mục con là 1 clone GitLab riêng; không có submodule/meta-repo) [ĐX: không có `.git` ở gốc; remote `http://gitlab.cyberlogitec.com.vn/clv-factory/{saas|com}/...`].
2. Deploy = **GitLab CI + Docker trên host runner (`docker run` trực tiếp)**; KHÔNG thấy K8s/Helm/Swarm/PM2 trong pipeline [ĐX: `deployment/.gitlab-ci-*.yml`]. 3 môi trường: `dev` (branch `develop`), `uat` (branch `uat`), `sy-uat` (branch `sy-uat`, chỉ portal + COM + SEOYOUNG).
3. Không có môi trường `prod`: các include `.gitlab-ci.yml`/`-test.yml`/`-production.yml` bị comment [ĐX: `saas-*/.gitlab-ci.yml`]; `Dockerfile.prod` thực tế phục vụ **UAT**.
4. Phát hành package: `@clv-factory-saas/saas-protobuf` (Changesets + GitLab npm registry project 1129, + Maven publish cho Java) và `@clt-saas-ui/saas-common-ui` (Changesets + registry project 1128).
5. Rủi ro chính: `.npmrc` của 3 repo COM chứa token literal; `cat .env` trong log CI; token nằm trong image; `docker system prune -a --volumes -f` trên runner dev; MRP/WMS không mount volume cho file upload (mục 6).

---------------------------------------------------------------------
## 1. Bảng hạ tầng/DevOps theo repo

Chung (trừ ghi chú): `stages: build -> deploy -> clean`; runner chọn theo tag; `docker login` bằng `REGISTRY_HOST/REGISTRY_USER/REGISTRY_PWD`; image `${REGISTRY_HOST}/saas/<tên>`; container `--memory=2g --memory-swap=2g --cpus=1.0`, `NODE_OPTIONS=--max-old-space-size=1024`, `--restart always`.

| Repo | Remote GitLab (repo) | Stack (package.json) | CI include | Runner tag | Image | Container | Registry npm đầu vào | Port dev |
|---|---|---|---|---|---|---|---|---|
| saas-bff | saas/saas-bff | NestJS 10 + GraphQL + gRPC client, ioredis, typeorm/pg | dev, uat | saas-be-dev / saas-be-uat | saas-bff | saas-bff-dev/-uat | 1129 (@clv-factory-saas), 895 (@clv-factory-com) | 9096 |
| saas-mrp-bff | saas/saas-mrp-bff | NestJS 10 + GraphQL | dev, uat | saas-be-* | saas-mrp-bff | saas-mrp-bff-* | 1129 + 895 | 9094 |
| saas-wms-bff | saas/saas-wms-bff | NestJS 10 + GraphQL | dev, uat | saas-be-* | saas-wms-bff | saas-wms-bff-* | 1129 + 895 | 9095 |
| saas-mrp-service | saas/**saas-mrp** | NestJS 10 gRPC + typeorm/pg | dev, uat | saas-be-* | saas-mrp-service | saas-mrp-service-* | 1129 | gRPC 50054 |
| saas-wms-service | saas/**saas-wms** | NestJS gRPC + typeorm/pg | dev, uat | saas-be-* | saas-wms-service | saas-wms-service-* | 1129 | gRPC 50055 |
| saas-mes-domain | saas/saas-mes-domain | NestJS gRPC + typeorm/pg + socket.io + Redis | dev, uat | saas-be-* | **saas-mes-service** (khác tên repo) | saas-mes-service-* | 1129 | gRPC 50056 |
| saas-lgs-service | saas/**saas-domain-importing-logistic** | NestJS gRPC + typeorm/pg (proto 0.1.67, cũ) | dev, uat | saas-be-* | saas-lgs-service | saas-lgs-service-* | 1129 | gRPC 50057 |
| saas-portal | saas/saas-portal | Next 16 / React 19 | dev, uat, **sy-uat** | saas-fe-dev / saas-fe-uat / portal-frontend-sy-uat | **portal-frontend** (dùng chung tên) | portal-frontend-dev/-uat/-sy-uat (4g RAM) | 1128 (@clt-saas-ui) | 3000 |
| portal-frontend | **saas/portal-frontend** (khác group path) | Next 13.5.4 / React 18 (legacy portal, common-ui 0.1.6) | dev (uat nằm inline trong file dev) | portal-frontend-dev / -uat | portal-frontend (tag `development`, `uat`) | portal-frontend-dev/-uat | 1128 + 740 (@clv-factory) | 3000 |
| saas-mrp-fe | saas/saas-mrp-fe | Next 16 / React 19, Apollo, common-ui 0.1.38 | dev, uat | saas-fe-dev / saas-fe-uat | saas-mrp-fe | saas-mrp-fe-* | 1128 | 3004 |
| saas-mes-fe | saas/saas-mes-fe | Next 16 / React 19, socket.io-client | dev, uat | saas-fe-* | saas-mes-fe | saas-mes-fe-* | 1128 | 3006 |
| saas-lgs-fe | saas/**saas-fe-logistic** | Next 16 / React 19 | dev, uat | saas-fe-* | saas-lgs-fe | saas-lgs-fe-* | 1128 | 3007 |
| saas-wms-fe | saas/saas-wms-fe | **CRA (react-scripts 5 + craco) / React 18**, Apollo 4, nginx ở prod | dev, uat | saas-fe-* | saas-wms-fe | saas-wms-fe-* | 1128 | 3005 |
| saas-common-ui | saas/saas-common-ui | Next 14 + tsup (thư viện UI) | CI riêng 163 dòng | saas-common-ui-dev | saas-common-ui:develop | saas-common-ui-dev (3g RAM, `yarn dev`) | 1128 (publish) | 3333 |
| saas-protobuf | saas/saas-protobuf | buf + ts-proto + Java(gradle) + Changesets | CI riêng 70 dòng | saas-protobuf-dev | (không image) | - | 1129 (publish) | - |
| COM/factory-com-backend-service | com/factory-com-backend-service | NestJS gRPC + typeorm/pg | dev, uat, sy-uat | saas-be-dev / saas-be-uat / factory-com-backend-service-sy-uat | factory-com-backend-service | *-dev/-uat/-sy-uat, **mount** `/data/factory-com-storage-<env>` | 895 | 50051 |
| COM/factory-com-bff | com/factory-com-bff | NestJS 11 + GraphQL 13 | dev, uat, sy-uat | saas-be-* / factory-com-bff-sy-uat | factory-com-bff | - | 895 | 9091 |
| COM/factory-com-frontend | com/factory-com-frontend | Next 16 / React 19 | dev, uat, sy-uat | saas-fe-* / factory-com-frontend-sy-uat | factory-com-frontend | (4g RAM) | 1128 (+740 trong .npmrc) | 3001 |
| COM/factory-com-protobuf | com/factory-com-protobuf | buf + ts-proto, 0.8.54 local | CI riêng 54 dòng (chưa đọc kỹ) | - | - | - | 895 | - |

[ĐX] nguồn: `*/deployment/.gitlab-ci-{dev,uat,sy-uat}.yml`, `*/package.json`, `*/env/.env.dev`.
Registry npm (GitLab Package Registry, http): 1129 = `@clv-factory-saas` (protobuf SaaS); 1128 = `@clt-saas-ui` (common-ui); 895 = `@clv-factory-com` (COM protobuf); 740 = `@clv-factory` (legacy: portal-frontend, COM FE); 1195 = `@clv-saas-sy` (SEOYOUNG).

### 1.1 Luồng pipeline [ĐX: `.gitlab-ci-dev.yml`, `.gitlab-ci-uat.yml` của saas-mrp-service]
- **build-source-<env>**: chạy khi `merge_request_event` có target = `develop`(dev) hoặc `uat`. Ghi `.npmrc` từ biến CI, `docker build --no-cache -f deployment/Dockerfile.dev|prod`, `docker push`. Tag: dev `develop-${CI_COMMIT_SHA}`; uat tag cố định `uat`.
- **deploy-source-<env>**: chạy khi `push` lên `develop`/`uat`. `envsubst < env/.env.template > .env(.production)` (biến lấy từ GitLab CI/CD variables), `docker pull`, `docker rm -f`, `docker run -d -p ${PORT}:${PORT} --env-file`. => downtime ngắn, không rollback tự động, không blue/green.
- **cleanup-<env>**: prune image/builder/container/volume/network; dev thêm `docker system prune -a --volumes -f`.
- `.gitlab-ci-uat.yml` khai `workflow:rules` (MR pipeline + branch pipeline nếu chưa có MR mở) và áp dụng cho cả dev khi cùng `include`.
- FE: không `--env-file`; env được bake lúc build (`envsubst < env/.env.template > .env` trong bước build) => đổi URL phải build lại image.
- portal-frontend (legacy) dùng `docker:19.03.13` + dind; uat-deploy `when: manual`; tag `development`/`uat`.

### 1.2 Dockerfile (deployment/)
- `Dockerfile.dev`: `node:20-bullseye` (BE, 2 stage) / `node:20-alpine` (FE); `yarn install && yarn build`, `CMD yarn start` (BE `nest start`); chạy root, không healthcheck. Layer chứa `.npmrc` đã ghi token (CI ghi trước `docker build`, `COPY . .`) [ĐX/GĐ].
- `Dockerfile.prod` (dùng cho UAT): multi-stage, `yarn install --production`, `rm -f .npmrc`, `tini`, `USER node`, `HEALTHCHECK wget`, `TZ=Asia/Ho_Chi_Minh`, `CMD yarn start:prod` (BE).
- saas-wms-fe `Dockerfile.prod`: build CRA -> `nginx:1.27-alpine`, `sed` đổi `listen` theo `PORT`, `nginx.conf` có SPA fallback + cache static. `Dockerfile.dev` chạy `yarn start` (craco dev-server) sau `yarn build`. `Dockerfile` + `docker-compose.{dev,prod}.yml` ở gốc wms-fe là **legacy** (node:16, TZ Asia/Bangkok), không dùng trong CI.
- **Dockerfile ở gốc** của saas-mes-domain, saas-lgs-service, saas-wms-bff, saas-lgs-fe là bản cũ (ARG/ENV nhúng DB_PASSWORD, JWT_SECRET, PAT token vào image) - CI không dùng (trỏ `deployment/Dockerfile.*`) nhưng là mẫu xấu.
- `saas-common-ui/Dockerfile`: `ARG/ENV SAAS_COM_UI_PAT_TOKEN`, `CMD yarn dev`.

---------------------------------------------------------------------
## 2. Kiến trúc triển khai suy ra được

```
Browser (cookie chung root domain, vd `.localhost.saas` -> SSO qua portal)   [ĐX: NEXT_PUBLIC_ROOT_DOMAIN]
   v
[saas-portal 3000] -> [mrp-fe 3004] [wms-fe 3005 CRA] [mes-fe 3006] [lgs-fe 3007] [com-fe 3001] [sy-fe 4001]
        |                 |              |             |                |
   com-bff 9091      mrp-bff 9094   wms-bff 9095   saas-bff 9096 (MES+LGS)
        | gRPC            | gRPC (MRP/MES/LGS/WMS/COM)  | gRPC
   com-backend 50051   mrp-service 50054   wms-service 50055   mes-domain 50056   lgs-service 50057
              \__ PostgreSQL (typeorm/pg, multi-tenant, vd schema `xoilac`) __/
   Redis (cluster/standalone, kênh mes.line-monitoring) <- mes-domain, saas-bff (ENABLE_REDIS/ENABLE_WS)
   service<->service gRPC: wms->mrp, mes<->mrp, mes<->lgs, lgs->mrp; mrp-service còn có MES_API_URL, LOGISTIC_API_URL
```
- [ĐX] FE <-> BFF: GraphQL (Apollo); upload qua cùng BFF (`NEXT_PUBLIC_UPLOAD_URL` trùng BFF). BFF <-> service: **gRPC** (`*_GRPC_ENDPOINT`). Contract dùng chung: `saas-protobuf` (+ `factory-com-protobuf` cho COM).
- [ĐX] Auth: `JWT_PUBLIC_KEY`, `INTERNAL_SERVICE_TOKEN`, `SYSTEM_USER_ID` ở mọi service; COM backend giữ `JWT_PRIVATE_KEY` và `DEFAULT_ADMIN_PASSWORD` (COM = identity/tenant/menu provider [GĐ về vai trò, ĐX về tên biến]).
- [ĐX] DB: **PostgreSQL** (pg + typeorm). Dev dùng 1 PG chung (host nội bộ `10.0.0.74:54325`, DB `SAAS_PRE_DEV`, user `dev_team`). COM có `DB_TEMPLATE` (`saas_template_dev_v1_0`) -> tạo tenant từ DB template [GĐ cơ chế].
- [ĐX] Cache/message: **Redis** (mes-domain, saas-bff; `cluster`/standalone, `REDIS_CLUSTER_NATMAP`), WebSocket/socket.io. **Không thấy Kafka/RabbitMQ** trong env/package của các repo trong phạm vi.
- [ĐX] File storage: **filesystem local** (`FILE_STORAGE_PATH=./storage/files`), không S3/MinIO. Chỉ COM backend mount host dir; MRP/WMS không mount.
- [ĐX không có bằng chứng] Logging/monitoring: **không thấy** Sentry/Prometheus/ELK/Grafana/OpenTelemetry trong env/dependency đã quét. HEALTHCHECK chỉ ở `Dockerfile.prod` (UAT).
- [ĐX] Hạ tầng chạy: **host đơn lẻ theo môi trường** với runner gắn tag (`saas-be-dev`, `saas-fe-dev`, `saas-be-uat`, `saas-fe-uat`, `*-sy-uat`); container chạy ngay trên host runner. Không có ingress/reverse proxy trong repo (chỉ nginx trong image wms-fe). [GĐ] có reverse proxy/DNS ngoài repo; domain thật dev/uat nằm trong biến CI (không thấy).
- [GĐ] SEOYOUNG là biến thể khách hàng dùng chung portal + COM (môi trường `sy-uat`), có service/protobuf riêng (`@clv-saas-sy`).
- `10.0.68.230` là host dev chạy BFF/service (xuất hiện trong .env.dev của lgs-service, portal) [ĐX].

---------------------------------------------------------------------
## 3. Phát hành package, build proto

### 3.1 saas-protobuf [ĐX]
- `@clv-factory-saas/saas-protobuf` v0.1.77 (local), `publishConfig.registry` = GitLab npm project 1129 (`http`).
- Công cụ: `buf` (lint/format/generate), `ts-proto` (`nestJs=true`, out `src/gRPC/generate`), `pseudomuto-doc` -> `docs/PROTO.md`; Java: `buf.gen.java.yaml` -> `gen/java`, `gradle publish` (Maven).
- Domain proto `src/app/`: `base, logistics, mes, mrp, payment, wms` (COM dùng `factory-com-protobuf` riêng).
- CI: `comment -> release -> maven-publish`. MR: `yarn buf:lint` + `changesets-gitlab comment`. `develop`: `yarn build:prod` + `yarn changesets-gitlab` (`INPUT_PUBLISH=yarn packages-publish` = `changeset version && changeset publish`) -> MR "Version Packages" tự động + publish. `maven-publish`: chỉ khi commit message bắt đầu `Version Packages` (tải buf `latest`, protoc 24.4, grpc-java 1.58.0 mỗi lần chạy).
- Local: `yarn generate:proto && yarn build:prod && ./scripts/manual_update_grpc.sh <mes|bff|lgs|mrp>` (copy `dist` vào repo anh em, **yêu cầu cùng cấp thư mục**). `scripts/buf-copy.sh` (`yarn buf:copy`) copy `dist` + `proto` vào `node_modules/@clv-factory-saas/saas-protobuf` của 8 repo, trong đó `saas-mes-service` và `saas-public-api` **không tồn tại** trong workspace; `manual_update_grpc.sh` còn trỏ `factory-mes-domain`, `factory-bff`, `saas-mrp` -> script lỗi thời.
- Điểm lệch: `.changeset/config.json` `baseBranch: "main"` trong khi quy trình dùng `develop`; `.npmrc` khai scope `@clv-factory` còn package là `@clv-factory-saas`; 20 file `java/.gradle/**` bị commit (đang modified/deleted trong working tree); có cả `package-lock.json` lẫn `yarn.lock`.
- Phiên bản tiêu thụ không đồng nhất [ĐX package.json]: saas-bff / saas-wms-bff / saas-wms-service = **0.1.78**; saas-mrp-bff / saas-mrp-service / saas-mes-domain = 0.1.77; saas-lgs-service = **0.1.67**; `factory-com-protobuf` 0.8.72 (bff, mrp-bff, wms-bff) vs 0.8.73 (COM). origin/develop local của saas-protobuf mới 0.1.77 => 0.1.78 là [GĐ: bản publish mới hơn clone local].

### 3.2 saas-common-ui [ĐX]
- `@clt-saas-ui/saas-common-ui` package.json local 0.1.13 trong khi FE dùng 0.1.34-0.1.38 (portal 0.1.36, portal-frontend 0.1.6): clone local **behind 78** commit (last 2026-03-03) -> clone cũ.
- CI `comment -> build -> publish -> deploy -> clean`: MR chạy `yarn lint`, `yarn build:prod` (tsup), `changesets-gitlab comment`, build image dev; `develop`: `publish-npm` (changesets, registry 1128) + `deploy-source` chạy container `saas-common-ui-dev` (port `${PORT}`, Next dev); bỏ qua commit "Version Packages".
- `PAT_TOKEN` truyền qua `--build-arg` (lưu trong lịch sử layer). Không có husky; có `.changeset/`.

---------------------------------------------------------------------
## 4. Biến cấu hình (tên khóa) tiết lộ hạ tầng

CI/CD variables [ĐX từ yml]: `REGISTRY_HOST, REGISTRY_USER, REGISTRY_PWD, PAT_TOKEN, SAAS_PROTO_PAT_TOKEN, COM_PROTO_PAT_TOKEN (Dockerfile cũ), JWT_PUBLIC_KEY, JWT_PRIVATE_KEY (COM), PORT, UAT_PORT, NEXT_PUBLIC_BFF_URL, NEXT_PUBLIC_PORTAL_URL, FACTORY_COM_BFF_SERVICE_NAME` + mọi biến `${VAR}` trong `env/.env.template`.

Runtime:
- BE service: `DB_HOST/PORT/NAME/USERNAME/PASSWORD/LOGGING`, `FILE_STORAGE_PATH`, `INTERNAL_SERVICE_TOKEN`, `JWT_PUBLIC_KEY`, `JWT_EXPIRATION` (wms), `PORT`, `SYSTEM_USER_ID`, `MES_API_URL`, `LOGISTIC_API_URL`, `WMS_GRPC_ENDPOINT` (mrp), `MRP_SERVICE_URL` (wms), `MES/MRP/LGS_GRPC_ENDPOINT`.
- MES/BFF: `ENABLE_REDIS, ENABLE_WS, REDIS_MODE, REDIS_URL, REDIS_CLUSTER_HOSTS, REDIS_CLUSTER_NATMAP, REDIS_CHANNEL_MES_LINE_MONITORING`; BFF: `COM/MRP/WMS/MES/LGS_GRPC_ENDPOINT, CORS_ALLOWED_ORIGINS`.
- COM backend: `DB_TEMPLATE, DEFAULT_ADMIN_PASSWORD, JWT_PRIVATE_KEY, JWT_PUBLIC_KEY`.
- FE Next: `NEXT_PUBLIC_{MRP_BFF|BFF|PORTAL|UPLOAD|ROOT_DOMAIN|SITE_MODULE|*_URL_FE}`; WMS FE (CRA): `REACT_APP_{PORTAL_URL,BACKEND_SERVER_URL,BFF_URL,UPLOAD_URL,SITE_MODULE}`.
- `env/.env.dev` và `.env.local` **được track trong git**, chỉ chứa host/port/user (không có khóa PASS/SECRET/TOKEN/KEY/PWD literal theo quét tên khóa) [ĐX].

---------------------------------------------------------------------
## 5. Script chạy local ở gốc & cấu hình IDE

- `ecosystem.config.js` (PM2): **chỉ 5 app** - `acc-service, acc-bff, acc-fe` (Accounting) và `com-service, com-bff` (clt-com). Không có MRP/WMS/MES/LGS/portal. Chạy node trực tiếp (`env-cmd.js`, `vite.js`) để tránh lỗi spawn EINVAL của Windows/Node 18+; log `./logs/*.log`; `NODE_OPTIONS=--max-old-space-size=4096` [ĐX].
- `start-all-services.ps1`: mở Windows Terminal nhiều tab `yarn start:local`/`yarn dev`. Đang **bật**: `COM\factory-com-bff`, `COM\factory-com-backend-service`, `Accounting\acc-fe/acc-bff/acc-service`. Các service còn lại (portal, mes, mrp, wms, lgs, SEOYOUNG) đang **comment** [ĐX].
- `.vscode/launch.json`: chỉ 2 cấu hình debug `acc-bff (REST :9098)` và `acc-service (gRPC :49152)` + compound [ĐX].
- `.claude/settings.local.json`: bật plugin `frontend-design`; `scheduled_tasks.lock`.
- `chat-trace-outbound-api.md` (gốc): trace luồng WMS `saveDelivery` -> MRP `validateDataOutAcc`/`updateActOutbound` -> downstream MES (2026-05-26) - tài liệu phân tích.
- Port local [ĐX .env.dev]: portal 3000, com-fe 3001, sny-dashboard 3002, mrp-fe 3004, wms-fe 3005, mes-fe 3006, lgs-fe 3007, sy-fe 4001; BFF com 9091, mrp 9094, wms 9095, saas-bff 9096; gRPC com 50051, mrp 50054, wms 50055, mes 50056, lgs 50057. Domain local `*.localhost.saas` (cần hosts file) để chia sẻ cookie qua `.localhost.saas`.

---------------------------------------------------------------------
## 6. Rủi ro / phát hiện bảo mật & vận hành (KHÔNG chép giá trị)

**Secret / lộ thông tin**
1. `COM/factory-com-backend-service/.npmrc` và `COM/factory-com-bff/.npmrc`: **token literal, tracked trong git**. `COM/factory-com-frontend/.npmrc`: token literal (2 token) nhưng không tracked. Các repo khác dùng placeholder `${...}` [ĐX]. Khuyến nghị rotate token, chuyển sang biến môi trường.
2. `.env.example` của saas-mrp-service và saas-wms-service có `DB_PASSWORD` literal (8 ký tự) và `JWT_PUBLIC_KEY` literal (khóa công khai) - cần xác nhận chỉ là giá trị mẫu [ĐX tồn tại; GĐ mẫu].
3. CI `saas-portal` (dev/uat/sy-uat) và `portal-frontend` (dev/uat) chạy `cat .env` -> in biến build vào log [ĐX]; chủ yếu `NEXT_PUBLIC_*` nên mức thấp-trung bình.
4. PAT trong image: `saas-common-ui/Dockerfile` (ENV), Dockerfile gốc wms-bff/mes-domain (ENV), `.npmrc` có token còn trong image dev [ĐX/GĐ].
5. Remote git và registry npm dùng `http://` (token qua HTTP không mã hóa) [ĐX].
6. `.env.local`/`.env.dev` commit IP/tên DB nội bộ (gồm DB `INFOERP` user `postgres` ở mrp-service `.env.local`).

**Vận hành**
7. Dev tag `develop-${CI_COMMIT_SHA}`: build ở MR pipeline (SHA nhánh MR) còn deploy ở push pipeline (SHA merge commit) -> `docker pull` có thể không có image nếu merge không fast-forward [GĐ, cần xác nhận cấu hình merge]. UAT dùng tag trôi `uat` (không bất biến, không rollback theo version).
8. `cleanup-dev` chạy `docker system prune -a --volumes -f` trên runner dev (xóa mọi image/volume không dùng, kể cả dự án khác cùng host) [ĐX].
9. CI không có bước test/lint/security scan cho service/BFF/FE (chỉ build image) [ĐX]; lint chỉ ở husky pre-commit và (common-ui/protobuf) job `comment`.
10. `FILE_STORAGE_PATH=./storage/files` của mrp-service không mount volume trong `docker run` -> mất file khi redeploy; chỉ COM backend mount `/data/factory-com-storage-*` [ĐX].
11. Không thấy healthcheck dev, monitoring, backup DB trong repo.
12. Tên không nhất quán: `saas-mes-domain` -> image `saas-mes-service`; `saas-portal` -> image `portal-frontend`; `saas-mrp-service` ↔ remote `saas-mrp`; `saas-wms-service` ↔ `saas-wms`; `saas-lgs-*` ↔ `saas-domain-importing-logistic`/`saas-fe-logistic`.
13. Script/README protobuf và `my_doc/cai dat submodule.txt` thuộc thời Java, lỗi thời.

**Điểm thiếu thông tin**
- Giá trị thật CI/CD variables (domain dev/uat, DB UAT, Redis), danh sách runner/host, reverse proxy/SSL, backup, logging tập trung: không có trong repo.
- Không có `prod`: không biết quy trình lên production [GĐ: thủ công hoặc hệ thống khác].
- `COM/factory-com-protobuf/.gitlab-ci.yml` chưa đọc chi tiết [GĐ: tương tự saas-protobuf].
- saas-protobuf 0.1.78 không có trong clone local.

---------------------------------------------------------------------
## 7. Quy ước / quy trình làm việc của team

**Git / branching** [ĐX từ git]
- Nhánh dài hạn: `develop` (-> dev), `uat` (-> uat), `sy-uat` (portal/COM/SEOYOUNG), `main`/`master` tồn tại nhưng không gắn deploy. `uat` thường chậm hơn develop (mrp-service: uat behind develop 23 commit).
- Flow: feature branch -> **MR vào `develop`** (CI build image ở MR event) -> merge = deploy dev; MR `develop` -> `uat` = build/deploy uat.
- Tên nhánh: `feature/SAAS-<mô tả>` (phổ biến nhất), `feat/SAAS/<...>`, `feature/BUG_<n>_...`, `<user>/feat|fix/<id>-...`, `<số>-<mô tả>` (protobuf). Merge commit mặc định GitLab (`Merge branch 'x' into 'develop'`).
- Commit message **không thống nhất**: `feature/SAAS: ...`, `feature(BUG_56) ...`, `Update WMS`, `fix-display-true-field`. Chỉ `saas-protobuf` có commitizen (`cz-conventional-changelog`) + devDependency commitlint nhưng **không có commitlint config / commit-msg hook** [ĐX].

**Husky / lint** [ĐX]
- 15/18 repo có `.husky/pre-commit` giống nhau: `yarn lint:fix && yarn format && yarn lint && yarn build && git add src (test)` (build đầy đủ mỗi commit, tự `git add`).
- `saas-protobuf`, `portal-frontend`: có `.husky/_` nhưng không có hook; `saas-common-ui`: không husky.
- `lint-staged.config.js` có ở lgs-fe, mes-fe, portal, wms-fe, protobuf, portal-frontend nhưng pre-commit không gọi lint-staged -> cấu hình không được dùng.
- Prettier ở mọi repo; ESLint `.eslintrc.js` hoặc `eslint.config.mjs`. Package manager **yarn v1** (`yarn.lock`; `.nvmrc` ở lgs-fe/mes-fe/portal); Docker dùng Node 20; không khai `engines`.

**Quy tắc Cursor/AI** (`.cursor/rules/`) [ĐX]
- `saas-agent-discipline.mdc` (alwaysApply): thay đổi tối thiểu, không refactor lan man, DRY/tái dùng; chống over-engineering (không thêm layer/wrapper dùng một lần, ưu tiên inline); hàm <= 20 dòng, lồng <= 2, <= 3 tham số, early return; tên domain cụ thể (không `handleData`...); **không dùng `map{A}To{B}`** -> `{target}From{source}` hoặc `{source}To{target}`; không thêm/nâng package nếu chưa duyệt; hỏi giải thích -> trả lời text, không sinh file/code.
- `saas-monorepo-boundaries.mdc` (alwaysApply): FE chỉ UI/format nhẹ; BFF aggregate + shaping (không domain logic, không persistence); Service giữ domain + persistence; không duplicate contract (GraphQL type, DTO, protobuf, enum) - dùng `saas-protobuf`/`saas-sy-protobuf`; **cho phép copy 100% code giữa repo độc lập**, không bắt buộc đồng bộ.
- `saas-fe-styling.mdc` (glob `**/*.tsx`): chỉ Tailwind, cấm inline style/styled-components; ngoại lệ icon Ant Design `style={{fontSize}}` và override `.ant-table-*` qua `<style>` scoped/CSS module.
- `design.md`, `proposal.md`, `tasks.md` (05/2026): kế hoạch **port trang Webix sang Next.js** cho `saas-mrp-fe` (35 trang, 6 xong): mẫu `page.tsx` + `useService.ts` + `<Entity>Modal.tsx`; luồng FE (Apollo/gql) -> BFF (NestJS GraphQL resolver + usecase -> gRPC) -> service (NestJS gRPC -> TypeORM/raw PG); component `SearchCard/SearchBarCLV/MrpTable/DateRangePickerCLV/InputCLV`; message code cố định (COM0067 insert, COM0028 update, COM0068 delete, COM0018 chưa chọn dòng, MRP0009 export trước khi search); kiểm tra `npx tsc --noEmit`; backend luôn lấy `co_cd` từ `getCurrentCoCd()`, không tin giá trị FE.

---------------------------------------------------------------------
## 8. Thư mục legacy / bản sao

Phương pháp: `git status -sb`, `git log`, `cat-file -e` (HEAD có trong repo hiện hành?), `ls-tree origin/develop`.

| Thư mục | Remote | Nhánh / trạng thái | Last commit | So với repo hiện hành | Kết luận |
|---|---|---|---|---|---|
| `MRP-old/saas-mrp-service` | **cùng remote** `saas/saas-mrp.git` | develop = origin/develop, 1 dirty | 2026-04-12 | HEAD là ancestor của `origin/develop` hiện tại. Hiện hành thay Java/Gradle bằng NestJS ở commit **"New MRP" 2026-04-22** (xóa `build.gradle`, thêm `nest-cli.json`). Thư mục cũ vẫn là **Java/Spring Boot (gradle)** | **Clone trước migration Java -> NestJS**; chỉ để đối chiếu nghiệp vụ/SQL gốc |
| `MRP-old/saas-mrp-bff` | cùng remote | develop, 1 dirty | 2026-04-18 | HEAD không là ancestor của develop hiện tại (viết lại "New MRP BFF" 2026-05-02); proto cũ 0.1.25 | Legacy |
| `MRP-old/saas-mrp-fe` | cùng remote | develop, 1 dirty | 2026-04-12 | **Webix** (package `rmp`); hiện hành là Next.js ("New MRP FE" 2026-05-02) | Nguồn Webix để đối chiếu khi port |
| `WMS-old/saas-wms` | cùng remote `saas-wms.git` | clean | 2026-04-12 | HEAD là ancestor của develop hiện tại; Java/Gradle; "New WMS" 2026-04-22 chuyển NestJS | Legacy trước migration |
| `WMS-old/saas-wms-bff` | cùng remote | clean | 2026-04-19 | HEAD không có trong repo hiện hành; viết lại "New WMS BFF" 2026-05-02 | Legacy |
| `WMS-old/saas-wms-fe` | cùng remote | clean | 2026-04-17 | HEAD là ancestor của develop hiện tại; CRA bản cũ | Legacy |
| `draft/saas-mrp-bff` | cùng remote | develop **ahead 150 / behind 192** | 2026-05-11 | Lịch sử phân kỳ (HEAD không có trong repo hiện hành); protobuf 0.1.53; có `proto/` local | **Bản nháp phân kỳ**, không tin cậy |
| `draft/saas-mrp-fe` | cùng remote | develop **ahead 143 / behind 234**; **8 file conflict merge (UU/AA)** gồm `.gitlab-ci.yml`, `deployment/*`, `MGT-COM-03/page.tsx`, `graphql/client.generated.ts` | 2026-05-11 | Next 16, common-ui 0.1.37; merge chưa xong | Bản nháp dở dang, không dùng làm chuẩn |
| `WMS/mrp` | **khác**: `clv-dev/factory/wms/mrp.git` | nhánh `mrp-pre-dev`, 152 remote branch | 2025-11-12 | Java + `front-end` (Webix); HEAD có trong lịch sử saas-mrp-service nhưng không thuộc develop | Nguồn gốc legacy (monolith Java + Webix) |
| `WMS/wms` | khác: `clv-dev/factory/wms/wms.git` | develop, 32 remote branch | 2025-06-13 | `client/` + `server/`; HEAD là ancestor của saas-wms-service develop (repo `saas-wms` tách từ đây) | Nguồn gốc legacy WMS |
| `SEOYOUNG/*` (5 repo) | `saas/saas-sy-{api,bff,fe,protobuf,service}.git` | sy-bff & sy-service ở `feature/SY-spec-config-information`; còn lại develop | 2026-03-18 .. 04-22 | **Sản phẩm khách hàng riêng, không phải bản sao**: pipeline riêng (dev/uat/sy-uat, runner `saas-sy-*`), protobuf riêng `@clv-saas-sy/saas-sy-protobuf` (registry 1195; repo commit nhiều file `.tgz`), dùng chung `factory-com-protobuf` + common-ui | Đang phát triển cùng nền tảng |
| `COM/*` (4 repo) | `com/factory-com-*.git` | develop, dirty nhẹ | 2026-05-15 .. 06-30 | **Repo đang dùng**; `factory-com-protobuf` behind 23 | Không phải legacy (`clt-com` là thư mục khác, ngoài phạm vi) |

Khuyến nghị khi audit:
- `MRP-old`, `WMS-old` = **tham chiếu Java/Webix trước 2026-04-22**; dùng để so SQL/nghiệp vụ khi port, không audit như code hiện hành.
- `draft` = không đáng tin (phân kỳ, merge dở); chỉ đọc nếu cần xem ý tưởng thử nghiệm.
- `WMS/mrp`, `WMS/wms` = nguồn gốc monolith 2025, chỉ cho "migration lineage".
- Repo hiện hành đang ở `feature/SAAS-sync-data-WMS-to-MES` (mrp-bff, mrp-fe, mrp-service, wms-bff, wms-service, protobuf), `saas-mes-fe` ở `feature/SAAS-wms-outbound`, `saas-wms-fe` ở `feature/SAAS-fix-bugs-receiving-list`, còn lại `develop` -> khi dẫn chứng phải ghi nhánh/commit. Có thay đổi chưa commit: mes-fe 1, mrp-service 1, wms-service 2, portal 1, protobuf 10 (chủ yếu `.gradle`), COM backend 1, COM bff 2.
- Clone cũ: `saas-common-ui` behind 78, `COM/factory-com-protobuf` behind 23, lgs-fe/lgs-service behind 1, saas-portal behind 2 (so với origin đã fetch).
- Mốc: dự án **viết lại từ Java (Spring Boot 2.4 / Java 8 / Gradle / Webix) sang NestJS + Next.js** vào 22/04/2026 (BE: "New MRP"/"New WMS"; BFF/FE: 02/05/2026) [ĐX: git log].

---------------------------------------------------------------------
## 9. `my_doc\` - tài liệu nội bộ (mức mục đích)

| File | Mục đích |
|---|---|
| `cai dat submodule.txt` | Hướng dẫn thời Java: `git submodule` kéo `saas-protobuf` vào `saas-mrp-service`, `./gradlew clean build` sinh Java từ `.proto`, checkout đúng tag. Lỗi thời sau migration NestJS. |
| `promt_review_code.txt` | Prompt mẫu "Senior Architect review code" (tiếng Việt): mục tiêu, ngữ cảnh cần điền, 6 bước phân tích, định dạng, quy tắc không phỏng đoán. |
| `code_review_mrp_service.md` + `code_review_saas_mrp_service.md.resolved` | Báo cáo review `saas-mrp-service` bản **Java 8/Spring Boot 2.4.1** (03/2026). Tham chiếu bản cũ, không áp dụng NestJS hiện tại. |
| `mrp-bff_code_review_report.md` = `code_review_report.md.resolved` | Hai file giống hệt (cmp): báo cáo review `saas-mrp-bff` (NestJS 10, gRPC tới MES/Logistics/MRP/Auth/COM). |
| `ddl_xoilac_mrp.txt` | DDL PostgreSQL schema `xoilac` (tenant demo, `co_cd='XOILAC'`) cho bảng MRP - minh chứng schema-per-tenant. |
| `mrp_schema_dummy_data_v2.md` | Đặc tả sinh dữ liệu giả cho schema `xoilac`. |
| `dummy_data_mrp.sql` | Script SQL dữ liệu giả (2026-03-08; thứ tự cate -> cust -> mtrl -> prod -> bom -> cust_ord -> pur_ord -> invt...). |
| `SEOYOUNG/wiki-specification-*.md` (2 file) | Trace luồng FE->BFF->BE màn Specification (SEOYOUNG): double-click chuyển trang; Edit -> Save. |
| `Accounting/` | Thư mục rỗng (ngoài phạm vi). |
| `tao ssh key.txt` | Bỏ qua theo yêu cầu. |

---------------------------------------------------------------------
## 10. Câu hỏi còn mở
1. Production nằm ở đâu / deploy thế nào? `main`/`master` có gắn prod không?
2. Domain thật, DB, Redis của dev/uat/sy-uat; reverse proxy/SSL ngoài repo?
3. Token trong `.npmrc` của COM (backend, bff, frontend) còn hiệu lực/đã rotate?
4. Cấu hình merge GitLab (fast-forward hay merge commit) - ảnh hưởng tag image dev `develop-${SHA}`.
5. Vì sao saas-protobuf 0.1.78 đã được tiêu thụ trong khi bản local/origin/develop là 0.1.77?
6. Nơi lưu file upload MRP/WMS ở dev/uat (volume nằm ngoài `docker run`?).
7. Có giám sát/log tập trung (ELK/Prometheus/Sentry) ngoài repo?
