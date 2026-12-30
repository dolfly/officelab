# DO-809-A 设计说明：officelab fork / dev 分支 / 私有镜像构建 / compose 初稿

> 交付物三件套之一（设计文档）。功能实现见 `.github/workflows/build-workspace-private.yml` 与 `deploy/docker-compose.yml`；自测结果见本卡交付评论。

## 1. 目标与边界

把上游 `dream-num/officelab` 变成我们自托管实例的镜像来源，但不向上游提合并 PR、不公开分发产物。本段（A 段）只做四件事：fork、分支策略、私有镜像构建、compose 初稿；**部署归 B 段 KO**。

红线：镜像内嵌闭源 `@univerjs-pro/*`（workspace 侧 115 个）与 `@univer-cli/*`（渲染），因此镜像**只进私有 registry**，绝不推公开 GHCR / Docker Hub。

## 2. 分支策略

| 分支 | 定位 | 规则 |
| --- | --- | --- |
| `main` | 上游镜像 | 只从 `dream-num/officelab:main` 同步，不直接提交、不向上游提 PR |
| `dev` | fix 与发布分支 | 我们的改动落这里；每次 push 触发镜像构建（`dev-<sha>` + `dev-latest`） |

- fork 已建：`dolfly/officelab`（default branch `main`，已与上游 `main` 对齐在 `67ed3bda`）。
- 本地克隆加了 `upstream` remote，便于后续 `git fetch upstream && git merge upstream/main` 同步。

## 3. 构建流水线

- 入口：仓内现成 `apps/workspace/Dockerfile`（`node:24-bookworm-slim` 多阶段，`corepack` + pnpm 11.24，锁 `--frozen-lockfile`）。
- 产出：`workspace` 镜像（web + server 一体，`PORT=3020`，数据目录 `/app/univer-workspace/.data`）。
- 流水线：`.github/workflows/build-workspace-private.yml`，触发 = `push` 到 `dev` 或 `workflow_dispatch`；`permissions: packages: write`；用 `GITHUB_TOKEN` 登录 GHCR，buildx 构建推送。
- 标签：`dev-<40位sha>`（钉死）、`dev-<7位sha>`（可读）、`dev-latest`（滚动）。

### 3.1 为什么 GHCR private，以及怎么保证 private

- 目标包名 `ghcr.io/dolfly/officelab-workspace`（无同名仓库）按预期是**用户级包**、默认 `private`。
- **关键坑（已踩并已修）**：流水线若用 `GITHUB_TOKEN` 登录 GHCR 推送，GitHub 会把包**自动关联到该 workflow 所在仓**（此处即公开 fork `dolfly/officelab`），并继承其 `public` 可见性——等于公开再分发闭源 Pro 包。因此登录必须改用 **PAT**（存为 repo secret `GHCR_PAT`，`write:packages` 作用域）：PAT 推送不会关联仓库，包保持用户级 `private`。
- 验收时用 `gh api /user/packages/container/officelab-workspace --jq .visibility` 确认是 `private`、且 `.repository == null`，并把结果贴进交付评论。
- **不**复用上游 `build-images.yml`：它写死推 `univer-acr-*.aliyuncs.com`（需要上游的 ACR 凭据），且是 `workflow_call` 可复用工作流，不适合我们的私有目标。

### 3.2 为什么暂不构建 metrics-api / mcp 镜像

上游还会构建 `colla-workspace-metrics-api`（`PORT=3030`）与 `colla-workspace-mcp`（渲染器，`PORT=3000`，带 chromium）。二者对「xlsx 导入 → 改值 → 读回」最小闭环**非必需**（workspace 服务自含 web+server）。A 段按卡面范围只出 `workspace` 镜像；后续需要时按同样的 `deploy/` 模式扩展 compose 即可。

## 4. compose 初稿（`deploy/docker-compose.yml`）

- **env**：SQLite + 本地 blob + 密码登录（默认即零密钥可启动）；`SECURE_COOKIES=false`（http 首启）/ HTTPS 后改 `true`；`UNIVER_DERIVATIVE_LICENSE_ENABLED=false`（不自动调 univer.ai）。
- **卷**：`officelab-data` 挂到 `/app/univer-workspace/.data`（SQLite + blob + license 状态全在卷内）。
- **healthcheck**：`node -e fetch('http://127.0.0.1:3020/healthz')`（镜像无 curl/wget，用 Node 内建 fetch）。
- **端口**：`3020:3020`；容器名 `officelab-workspace`（`officelab-` 前缀，符合运维约定）。
- `.env.example` 提供可选覆盖项，B 段可 `cp .env.example .env`。

## 5. 许可状态（须随卡记录）

- 内置 dev license：仅 `localhost / 127.0.0.1`，**2027-02-03 到期**。
- 自建实例自动注册可拿到的授权域：仅 `*.localhost + 10/8 + 172.16/12 + 192.168/16`。
- 公网域 `office.n.cofire.cn` **不在授权范围内**；启用自动注册也覆盖不到。→ B 段必须：默认开访问限制（EdgeOne IP 白名单或 Basic Auth）+ 在卡上写清许可状态，最终是否补齐正式许可由 dolfly 定。

## 6. 交给 B 段（KO）的内容

1. 镜像：`ghcr.io/dolfly/officelab-workspace:dev-<sha>` + digest（见交付评论）。
2. 拉取凭据：私有 GHCR 需 `docker login ghcr.io`（`read:packages` 作用域的 token）。
3. `deploy/docker-compose.yml` + `deploy/.env.example`（复制到 `/root/projects/officelab/`）。
4. 回滚点约定（B 段执行）：记上一镜像 tag + 上一版 compose 路径。
