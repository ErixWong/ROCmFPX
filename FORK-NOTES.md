# FORK-NOTES — 本 fork 的状态说明

> 这个文件只存在于 fork（`ErixWong/ROCmFPX`），上游 `ciru-ai/ROCmFPX` 没有它，
> 所以从上游同步时不会撞车。以下坐标均为 2026-12-16（UTC+8）现验。

## 这个 fork 是干什么的

从 `ciru-ai/ROCmFPX` fork 出来，用来给自己出一个 ROCm 方向的容器镜像。

- 产物：`ghcr.io/erixwong/rocmfpx`，**最后一次推送 2026-08-09**（`Build and publish ROCmFPX image` run #3，成功），此后没再推过。
- 另一个镜像工作流 `Publish Docker image`（`docker.yml`）在本 fork 上一次都没跑过。

## 现在的决定（2026-12-16）

- 这个镜像本机**已不需要**；fork 先当参考代码留着，暂不删也不归档。
- 本 fork 上**不再自动产生任何 workflow run**（仓库级 Actions 总闸已关，见下面「仓库级 Actions 总闸」一节）。
- 因此下面「已知不修」那条不去修。

## 已停用的定时工作流（原因：fork 上跑没有意义 / 烧 Actions 额度）

| workflow | 文件 | 怎么停的 | 落在哪 |
| --- | --- | --- | --- |
| Build Actions Cache | `.github/workflows/build-cache.yml` | 注释 `schedule` | `680da63ec` |
| Close inactive issues | `.github/workflows/close-issue.yml` | 注释 `schedule` | `680da63ec` |
| Update Winget Package | `.github/workflows/winget.yml` | 注释 `schedule` | `680da63ec` |
| CI (msys) | `.github/workflows/build-msys.yml` | 注释 `schedule` | PR #2（merge `3f1d1536c`） |
| CI (cross) | `.github/workflows/build-cross.yml` | 注释 `schedule` | PR #2 |

五个都只注释 `schedule`，`workflow_dispatch` 保留。（要手动跑之前得先重新打开仓库级总闸，见下一节。）

复核方式（两条都要过）：

```bash
# 1. 文件面：main 上不该再有任何生效的 cron
for f in $(git ls-tree -r --name-only origin/main .github/workflows | grep '\.yml$'); do
  git show "origin/main:$f" | grep -q '^  schedule:' && echo "STILL SCHEDULED: $f"
done

# 2. 服务端：schedule 端点应返回 404（GitHub 已不持有该工作流的排程）
gh api "repos/ErixWong/ROCmFPX/actions/workflows/<id>/schedule"
```

## 仓库级 Actions 总闸已关闭（2026-12-16）

- 现验：`GET /repos/ErixWong/ROCmFPX/actions/permissions` → `{"enabled": false, "sha_pinning_required": false}`。
- 含义：本 fork 上**任何事件都不会再起 run** —— `push` / `pull_request` / `pull_request_target` / `workflow_dispatch` 全部不再跑。
  已有的 run 与日志保留，`ghcr.io/erixwong/rocmfpx` 那个包不受影响，也不会再被推新版本。
- 为什么不只改文件：main 上共 42 个 workflow 文件，其中 **31 个带 `push` / `pull_request`**，另有
  `labeler.yml` 挂 `pull_request_target`、`ai-issues.yml` 挂 `issues` —— **共 33 个有自动触发**；
  纯 `workflow_dispatch` 的只有 6 个（含两个镜像工作流与已停的 4 个），另 3 个只能被 `workflow_call` 调用。
  那 31 个现在不跑是因为 push 都带 `paths:` 白名单（只列源码、`**/*.cpp`、`**/CMakeLists.txt` 这类），
  **但同步上游代码会命中白名单而集体起跑**。逐个改文件会跟上游大面积分叉，所以直接关仓库级总闸。
- 关掉之前另外两条会自动跑的作业（现在都不再产生 run）：`Pull Request Labeler` 挂 `pull_request_target`，
  每次开 PR 红一条（`startup_failure`，jobs = 0，API 侧无日志可查）；`AI review (issues)` 挂 `issues`（未观到它失败）。
  实测例：run 49740623685（开 PR #3 时，2026-12-16 15:05 本地）= `startup_failure`。
- 恢复方法（真要手动跑一次镜像或 CI 时）：

  ```bash
  gh api -X PUT repos/ErixWong/ROCmFPX/actions/permissions --input <(echo '{"enabled":true,"allowed_actions":"all"}')
  gh workflow run "Build and publish ROCmFPX image" -f target=server   # 跑完记得把总闸关回去
  ```

  重新开闸**不会复活任何定时**：5 个 cron 已在文件里注释掉，服务端排程也是空的。
- 其他「自动更新」入口（均现验为无）：main 上无 `dependabot` / `renovate` 配置，无 dependabot 分支，
  仓库 `allow_auto_merge: false`，与上游的 sync 一直是手动。

## 已知不修：UI 资源判据与 HF bucket 现状不符

- 位置：`tools/ui/embed.cpp` 里的 `required_check checks[]`（2026-12-16 时在 188-202 行；行号会随同步漂移，按内容找）。
  它要求被嵌入的 asset 集合中存在 `bundle[hash].js`、`bundle[hash].css`、`workbox[hash].js`（按文件名字面匹配：`bundle` 前缀 + 对应后缀）。
- 现状：HF bucket `ggml-org/llama-ui` 的 `latest` 归档根级只有 `index.html`、`manifest.webmanifest`、`sw.js`、`service-worker.js`、`build.json`、`config.json` 这类文件，入口脚本在 `_app/immutable/entry/{app,payload,start}.<hash>.js`，样式在 `_app/immutable/assets/*.css`；整棵树里没有任何 `bundle*` 或 `workbox*` 文件。⇒ 那三条判据永远不满足。
- 表现：构建到「Provisioning UI assets」一步，`llama-ui-embed` 打印 `missing required asset(s)` 并返回 1，`scripts/ui-assets.cmake` 的 `emit_files()` 随即 `FATAL_ERROR "UI: llama-ui-embed failed (1)"`。
- 影响面：**所有构建 UI 目标的路径**，不只是上面那两个定时任务。
- `HF_VERSION=b1` 下载失败是设计内的回退，不是故障：`scripts/ui-assets.cmake` 的 `resolve_version()` 用 `cmake/build-info.cmake` 里的 `BUILD_NUMBER` 拼 `b<NN>`（本 fork 拼出 `b1`），取不到就回退 `latest` 并成功解包（日志里 `archive verified and extracted`）。
- 上游 `ciru-ai/ROCmFPX` 的 CI (msys) 每周调度 12 次全是 failure，这坑大概率上游共有。真要修就改上面那三条判据，认 `_app/immutable/entry/` 的入口 chunk 与 `_app/immutable/assets/` 的入口 css，`workbox[hash].js` 那条要么删掉要么改认 `service-worker.js`；改的目的是保留它原本的意图 —— 别把空/半套 dist 嵌进二进制。
