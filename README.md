# AstrmiraVideo

**双轨 AIGC 视频与图像生产工作台**：基于 `Node 22 + Fastify 5 + React 19` 构建，打通「自然语言 / 参考图 → DAG 节点编排 → 多机异构算力调度 → 浏览器端多轨剪辑成片」全链路。支持自托管 **ComfyUI 集群（本地/远程 GPU）** 与 **火山方舟 Seedance（BYOK）** 双执行轨，严格采用共享契约（`Zod`）与端到端冒烟门禁保障工程可靠性。

> **架构定位**：轻量级单实例自托管控制面。门面服务（Web UI + SQLite 任务调度 + 产物媒体存储）与 GPU 算力节点解耦部署，通过 `COMFYUI_SERVERS_FILE` 即可横向挂载多台异构显卡机器，前置由 Caddy 提供访问口令保护与 Range 媒体反代。

[![Backend](https://img.shields.io/badge/backend-Node%2022%20%2B%20Fastify%205%20%2B%20SQLite-3178c6)](docs/CONTRACT.md)
[![Frontend](https://img.shields.io/badge/frontend-React%2019%20%2B%20Vite%206-61dafb)](docs/CONTRACT.md)
[![Contract](https://img.shields.io/badge/CONTRACT-V2.111-success)](docs/CONTRACT.md)

---

## 核心能力

### 1. 双轨异构推理与算力调度
- **自托管算力轨 `host-comfyui`**：解耦底层模型与工作流模板（通过 `COMFYUI_TEMPLATE_DIR` 加载 JSON 模板并动态注入参数），统一支持文生视频 / 图生视频 / **首尾帧生成** / 文生图 / 参考图驱动；支持按分辨率与算力梯度路由至多台 GPU 实例（如 3080 跑 480p、5090 跑 720p），并基于实机压测系数向前端输出耗时预估。
  - *实测基准（2026-10-30，RTX 4080 32GB + ComfyUI 0.43）*：H3 `i2v` 首帧 SSIM `0.968`；`fl2v` `608×352×124` 帧耗时 `173s`（热）/ `294.7s`（冷）；MOSS `t2i` `1024×576`。
- **云端轨 `cloud-volcano-seedance`（BYOK）**：对接火山方舟 Seedance，凭据仅驻留客户端本地并在请求头透传（服务端无落盘）；模型未开通时返回明确上游诊断错误；提交前提供纯前端价目预估（实际结算以云厂商账单为准）。

### 2. DAG 节点画布、主体复用与幂等编排
- **无限画布与主体一致性（`#/canvas`）**：支持节点图可视化生成与引用素材库 / 主体库；主体通过 `subjectId` 绑定，主体资产删除后节点优雅降级为「未知主体」而不破坏图结构。
- **拓扑编排与幂等控制（`#/plan`）**：自动校验有向图拓扑执行顺序并定位节点阻塞原因，支持单节点重试与显式换代重跑；基于确定性幂等键防连击重复提交。
- **可观测统计面板（`#/stats`）**：汇总真实分位数耗时（P50 / P95）、失败错误码分布与 ComfyUI 进度通道连接状态。

### 3. 音频合成与时间轴自动混音（V2.103+）
- **配音与配乐双通道**：剪辑台「声音」面板支持文本配音（`MiMo TTS` 云端接口，界面显式标注数据出网边界）与本地音效/配乐生成（自托管 `ComfyUI` + `Stable Audio 3 Small`，数据不出本机）。
- **自动化混音落轨**：生成音频自动对齐音效轨，支持超长裁齐、配乐不足循环铺满及默认 `0.35` 音量压低避让旁白。
- **Pre-flight 引擎健康校验**：通过 `GET /api/audio/engines` 实时探测配置与模型权重状态，缺项时接口层快速失败（`503`）并给出清晰指引，不静默积压死单。

### 4. WebCodecs 浏览器端剪辑与画布数据可靠性
- **零服务端算力导出**：浏览器端多轨时间轴支持转场、字幕与音效编排，通过 `WebCodecs` 本地导出成片并直接入库归档；支持多项目维度隔离素材与历史。
- **并发编辑与防丢失保护**：打开即读无空写、串行落盘配 `revision` 乐观锁、网络抖动同内容重放幂等成功、多标签页并发编辑互斥提示、远端画布被删时提供「另存为新画布」救援，未确认批次回执在顶栏展示「待核对」状态。

---

## 架构边界与工程原则

| 设计决策 | 实现与考量 |
|---|---|
| **轻量单实例自托管** | 定位单人/内部工作台，采用 Caddy Basic Auth 与 SQLite 单库架构，保持极低运维复杂度与清晰数据边界 |
| **工作流与引擎解耦** | 模型权重与 ComfyUI JSON 模板完全外置，不绑定特定版本模型，便于快速替换新工作流 |
| **Fail-Fast 显式诊断** | 缺失模板、模型权重或 API Key 时直接拦截并提示明确修复动作，杜绝静默失败与虚假进度 |
| **测试夹具严格隔离** | 夹具 Provider 仅服务 CI 与离线冒烟验证，界面与状态数据显式标识夹具身份 |

---

## 快速开始

```bash
cp .env.example .env          # 填写 COMFYUI_BASE_URL（或通过 X-Provider-Key 走云端轨）
pnpm install
pnpm dev                      # 同时启动 Fastify 后端与 Vite 前端热更

# 生产同构本地验收（单进程托管 API + /media + 前端构建产物）
pnpm build && pnpm serve:local   # 默认监听 http://127.0.0.1:3000（支持 --fixture 零成本验收）
pnpm smoke:ui                    # 可选：真实浏览器 UI 冒烟验证（非 CI 强制门禁）
```

**核心自动化冒烟命令**（完整判据见 [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)）：

```bash
pnpm smoke:image       --seed <原始照片>                              # 超清 2× / 蒙版重绘 PSNR / 扩图验收
pnpm smoke:audio                                                      # 旁白与配乐双轨窄带频谱归因
pnpm smoke:audio:panel                                                # 文本 → 音频 → 自动落轨 → 导出全链路
pnpm smoke:audio:prod  --base <部署地址>                              # 线上双音频引擎连通性验证
pnpm smoke:fl2v        --base <ComfyUI> --first A.png --last B.png    # 首尾帧接线与相对 SSIM 归属校验
pnpm smoke:canvas:save                                                # 乐观锁落盘 / 跨标签冲突 / 删除救援验收
pnpm smoke:offline     --base <部署地址>                              # GPU 离线时 503 降级与云端隔离验收
```

**本地算力轨与音频环境变量（按需开启）**：

```bash
EXPOSE_HOST_LOCAL_TRACK=1
COMFYUI_BASE_URL=http://127.0.0.1:8188
COMFYUI_TEMPLATE_DIR=./comfy-templates     # 模板 JSON 目录
PUBLIC_BASE_URL=http://127.0.0.1:3000      # 上游回拉 task 产物时必填

# 声音引擎（可选，双轨独立）
COMFYUI_AUDIO_BASE=http://127.0.0.1:8190   # 部署 Stable Audio 权重的 ComfyUI 实例
MIMO_API_KEY=...                           # 云端配音接口 Key
```

查看当前音频引擎真实就绪状态（亦可直接在界面左栏点击「🔍 检测本地引擎」触发实测）：

```bash
curl -s http://127.0.0.1:3000/api/audio/engines
```

Node 运行时版本以 `.nvmrc`、CI 与生产镜像一致锁定为 **Node 22**。

---

## 系统架构一屏

```text
浏览器 ── HTTPS ──> Caddy（Basic Auth 门禁 + 反向代理）
                      │
                      ├── /api/*    ──> Fastify（SQLite 任务表 / 队列调度 / 模板注入）
                      └── /media/*  ──> 产物媒体直链（支持 Range 拖拽）

Fastify ── HTTP ──> 自托管 ComfyUI 集群（3080 / 4080 / 5090，支持多机挂载）
        └─ HTTPS ─> 火山方舟 Seedance（BYOK：请求头透传，服务端不落库）
```

GPU 节点算力选型与部署步骤详见 [docs/LOCAL-GPU-DEPLOY.md](docs/LOCAL-GPU-DEPLOY.md) 与 [docs/DEPLOYMENT-RUNBOOK.md](docs/DEPLOYMENT-RUNBOOK.md)。

---

## 仓库结构

```text
packages/shared/   共享契约（Zod Schema）与前后端纯函数（请求、任务视图、画布文档、编排、主体、观测）
backend/src/       Fastify 路由 / Provider 适配（ComfyUI、火山方舟）/ 任务队列 / Store / 观测
frontend/src/      React 19 应用（创作、总览、视频库、画布、编排、观测、技能、日志）与剪辑引擎
scripts/           本地单进程托管、端到端冒烟、ComfyUI 验收及发布脚本
```

[docs/CONTRACT.md](docs/CONTRACT.md) 为跨端协议唯一事实源，后端 Zod Schema 会自动剥离未声明字段；所有接口或文档结构变更均遵循「契约先行」原则。

---

## 文档导航

完整文档索引见 [docs/README.md](docs/README.md)，常用参考如下：

| 文档 | 用途 |
|---|---|
| [docs/GUIDE.md](docs/GUIDE.md) | 界面操作指南（含声音面板与画布防丢失机制截图说明） |
| [docs/CONTRACT.md](docs/CONTRACT.md) | 前后端接口、请求体与画布文档结构协议规范 |
| [docs/PLAN.md](docs/PLAN.md) | 架构决策记录与迭代进度台账 |
| [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) | 各模块可重复验证的冒烟命令与验收判据 |

---

## 工程规范与 CI 门禁

1. **契约驱动开发**：请求体、文档结构或路由变更先升级 `CONTRACT` 版本号，再同步前后端实现。
2. **可观测与诚实报错**：耗时、失败率与状态统计均源自真实执行记录，拒绝伪造进度与静默吞错。
3. **CI 统一门禁**：
   ```bash
   pnpm lint && pnpm type && pnpm test:contract && pnpm test:coverage && pnpm --filter frontend test && pnpm build
   ```
   （`pnpm smoke:ui` 为本地可选浏览器冒烟，规则详见 [AGENTS.md](AGENTS.md) 第 1 条。）

---

## License

第三方依赖与素材许可清单见 [NOTICE](NOTICE)。
