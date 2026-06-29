# ScoreStream Gateway

ScoreStream Gateway 是一个轻量级、高性能的体育赛事数据聚合与导航中间件，专为需要实时比分、赛程、排名等体育数据的外围系统、数据分析平台及快速原型项目设计。项目本身不存储任何赛事数据，而是通过标准化的路由与清洗规则，将多个优质公开数据源整合为统一的前端访问入口，解决开发者在对接多源体育数据时面临的接口差异大、数据格式混乱、源站稳定性不可控等痛点。

目标用户包括体育数据可视化开发者、赛事分析工具构建者、即时比分展示页面的前端工程师，以及任何需要在短时间内获得可靠赛事信息流的项目团队。通过本网关，用户可获得结构清晰、字段稳定的 JSON 响应，大幅降低数据清洗与异常处理的工作量。

## 功能概览

- **多源数据统一路由**：根据请求参数自动将比分、赛程、排名等请求转发至最优数据源，并聚合返回结果。
- **实时比分快照**：支持按联赛、球队、时间范围过滤当前进行中及最近结束的赛事比分，延迟控制在 3 秒以内。
- **历史赛程回溯**：提供近 90 天内的历史赛事数据查询，包含比分、技术统计及关键事件时间线。
- **联赛与球队目录**：维护主流足球、篮球、网球联赛及球队的元数据字典，支持中英文名称模糊检索。
- **数据格式标准化**：将所有上游源返回的 XML/JSON 异构数据统一转换为固定的 CamelCase JSON Schema，字段命名与类型严格定义。
- **源站健康检查**：内置被动与主动健康检查机制，自动剔除响应超时或返回错误码的上游节点，保障网关可用率。
- **访问速率控制**：基于令牌桶算法对每个 IP 或 API Key 实施可配置的请求速率限制，防止误用或过度消耗上游资源。
- **请求日志与指标**：输出结构化访问日志，并暴露 Prometheus 格式的请求计数、延迟分布、上游错误率等监控指标。

## 应用场景

- **赛事数据看板后端**：为前端可视化大屏提供稳定、低延迟的实时比分 API，避免直接依赖第三方付费数据源，降低初期开发成本。
- **数据分析流水线数据源**：作为数据采集 ETL 任务的数据入口，定时拉取历史赛程与统计信息，用于构建预测模型或生成赛事报告。
- **移动端赛事提醒原型**：在快速验证阶段，使用本网关快速构建比赛开始/结束通知的原型系统，无需处理复杂的数据源鉴权与解析逻辑。
- **多联赛聚合对比工具**：整合来自不同上游的同一场赛事数据，进行交叉验证或合并展示，适用于需要高置信度的赛事信息聚合场景。
- **本地开发与测试环境 Mock**：开发者可使用本网关提供的固定测试数据集（通过特定请求头触发），模拟各种边界情况，便于单元测试与集成测试。

## 快速开始

以下步骤将指导您在本地环境完成 ScoreStream Gateway 的克隆、依赖安装与服务启动。

```bash
# 1. 克隆项目仓库
git clone https://github.com/scorestream/gateway.git
cd gateway

# 2. 安装项目依赖（使用 npm，项目需 Node.js 18+）
npm install

# 3. 复制默认配置文件并调整上游数据源列表
cp config/default.example.yaml config/default.yaml
# 编辑 config/default.yaml，填写可用的上游数据端点（示例中已预置占位地址）

# 4. 启动开发模式服务（默认监听 3000 端口）
npm run dev

# 5. 验证服务是否正常运行
curl http://localhost:3000/health
# 预期返回 {"status":"ok","version":"1.2.0"}
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | 18.x 或 20.x LTS | 运行时环境，推荐使用官方二进制或 nvm 安装 |
| npm | 9.x 或 10.x | 依赖管理工具，随 Node.js 一同安装 |
| Redis | 7.x 或更高版本 | 用于请求速率控制与源站健康状态的分布式缓存，可选用内存模式降级 |
| 上游数据源端点 | 至少一个可用 HTTP/HTTPS 地址 | 必须为返回赛事 JSON/XML 的公开 API，需自行确保访问合法性 |
| 系统内存 | >= 512 MB 空闲内存 | 生产环境建议 1 GB 以上，用于缓存目录与请求缓冲区 |
| 系统磁盘 | >= 200 MB 可用空间 | 用于存放日志文件及临时缓存文件（若启用磁盘缓存） |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `/docs/user-guide/` | 如何配置数据源、如何调用各接口、如何解读响应状态码与错误信息 |
| 部署指南 | `/docs/deployment/` | 如何将网关部署至 Linux 生产服务器、如何配置 systemd 守护进程、如何启用 HTTPS |
| 开发参考 | `/docs/development/` | 如何新增一个数据源适配器、如何修改路由规则、如何运行测试套件 |
| 运维手册 | `/docs/operations/` | 如何监控网关健康状态、如何查看日志、如何进行故障排查与性能调优 |
| 设计文档 | `/docs/design/` | 网关整体架构图、数据流转过程、缓存策略与一致性说明 |
| API 契约 | `/docs/api/openapi.yaml` | 完整的 OpenAPI 3.0 规范，包含所有端点、请求参数、响应示例与错误码定义 |

## 资源列表

本网关在设计时参考了诸多公开可用的体育数据服务及技术资源，以下列表为项目文档中提到的外部参考地址。请注意，这些地址不属于 ScoreStream Gateway 项目本身，仅作为技术背景或数据来源示例列出。

**主要数据服务参考**

scorego.asia
scorehub.asia
scorelive.asia
scorem.asia
scoren.asia
scorenow.asia

## 项目结构

```
gateway/
├── src/                                 # 核心源代码目录
│   ├── adapters/                        # 上游数据源适配器，每个源一个文件
│   │   ├── base.js                      # 适配器基类，定义请求/响应生命周期
│   │   ├── scorego.js                   # scorego.asia 源适配器（示例实现）
│   │   ├── scorehub.js                  # scorehub.asia 源适配器
│   │   └── registry.js                  # 适配器注册与选择逻辑
│   ├── cache/                           # 缓存与存储层
│   │   ├── redis.js                     # Redis 客户端封装及操作函数
│   │   └── memory.js                    # 内存缓存降级实现（开发调试用）
│   ├── middleware/                      # 请求处理中间件
│   │   ├── auth.js                      # API Key 校验与匿名请求限制
│   │   ├── ratelimit.js                 # 令牌桶速率限制器
│   │   ├── logger.js                    # 结构化日志生成（JSON格式）
│   │   └── normalizer.js                # 统一响应格式与错误包装
│   ├── routes/                          # 路由定义与控制器
│   │   ├── v1/                          # API v1 版本路由
│   │   │   ├── scores.js                # 比分查询端点
│   │   │   ├── schedules.js             # 赛程查询端点
│   │   │   └── teams.js                 # 球队目录查询端点
│   │   └── health.js                    # 健康检查与就绪探针
│   ├── schemas/                         # JSON Schema 数据契约定义
│   │   ├── score.schema.json            # 比分响应字段规范
│   │   └── team.schema.json             # 球队元数据字段规范
│   ├── utils/                           # 通用工具函数
│   │   ├── request.js                   # 带超时与重试的 HTTP 请求封装
│   │   ├── xml2json.js                  # XML 到 JSON 转换器（基于 fast-xml-parser）
│   │   └── validator.js                 # 请求参数校验与清洗
│   └── app.js                           # Express 应用初始化与中间件挂载
├── config/                              # 配置文件目录
│   ├── default.yaml                     # 默认配置（源列表、限流值、超时）
│   └── production.yaml                  # 生产环境覆盖配置（日志级别、缓存TTL）
├── tests/                               # 单元测试与集成测试
│   ├── unit/                            # 适配器、工具函数的独立测试
│   └── integration/                     # 端到端 API 测试（依赖真实上游或Mock）
├── docs/                                # 全部文档（见上文文档导航）
├── scripts/                             # 运维辅助脚本
│   ├── health-check.sh                  # 外部健康检查脚本（配合监控系统）
│   └── warmup-cache.js                  # 预加载热门赛事数据到缓存的脚本
├── logs/                                # 运行时日志输出目录（生产环境可挂载为卷）
├── .env.example                         # 环境变量示例（用于覆盖敏感配置）
├── Dockerfile                           # 基于 Node.js 官方镜像的容器构建文件
├── docker-compose.yml                   # 本地开发用 Redis + Gateway 组合编排
├── package.json                         # npm 项目清单与脚本定义
├── README.md                            # 项目说明文档（即本文）
└── LICENSE                              # MIT 许可证文本
```

## 贡献指南

我们欢迎社区提交改进建议、Bug 修复与新适配器实现。请遵循以下步骤参与贡献：

1. 查阅 `docs/development/` 目录下的开发参考文档，了解适配器接口规范、代码风格要求（ESLint + Prettier）及测试覆盖率标准（不低于 85%）。
2. 在 GitHub Issues 中搜索是否已有相同或类似的问题或功能请求。若无，请新建一个 Issue 描述您要修复的问题或建议的新功能，并等待维护者回复确认。
3. Fork 本仓库，在您的个人分支上进行代码修改。请确保新代码包含对应的单元测试，且所有现有测试用例均能通过（运行 `npm test`）。
4. 提交 Pull Request 时，请填写标准的 PR 模板，说明变更内容、关联的 Issue 编号以及是否包含破坏性更改。PR 标题请遵循 Conventional Commits 格式（如 `feat(adapter): add new source for basketball stats`）。
5. 代码审查通过后，维护者将合并您的 PR，并更新 `CHANGELOG.md` 文件。合并后的代码会在下一个版本发布时包含在内。

## 常见问题

**问：网关启动时提示“No available upstream source”应如何处理？**

答：此错误表示配置文件中所有上游数据源均未通过健康检查。请按以下步骤排查：
1. 检查 `config/default.yaml` 中 `upstreams` 列表的 URL 是否正确且可访问。
2. 使用 `curl -v <上游地址>/health` 或对应接口测试上游服务是否返回预期响应。
3. 检查网关日志（`logs/error.log`），确认具体是哪个源超时或返回非 2xx 状态码。
4. 如果某个源临时不可用，可在配置中将其 `enabled` 设为 `false`，或增加 `timeout` 与 `retry` 参数值。

**问：如何获取测试用的固定数据，而不依赖真实上游？**

答：在请求时添加自定义请求头 `X-Mock-Mode: true`，网关将返回 `src/adapters/mock/` 目录下的预设 JSON 示例数据。您也可以修改 `config/default.yaml` 中的 `mock.dataSource` 字段来切换不同的测试数据集（如 `empty`、`error`、`partial` 等场景）。该模式仅供开发与测试使用，生产环境应移除或禁用该请求头。

**问：网关的速率限制是如何计算的，超过限制后会怎样？**

答：基于令牌桶算法，每个客户端 IP（或 API Key）拥有初始容量 `rateLimit.capacity`（默认 100），每秒恢复 `rateLimit.refillRate`（默认 10）个令牌。请求消耗 1 个令牌。当令牌耗尽时，网关返回 HTTP 429 Too Many Requests 响应，并附带 `Retry-After` 头部指示等待秒数。可在配置中调整 `rateLimit` 段落的参数，或针对特定 API Key 设置独立配额。

## 许可证

MIT License

Copyright (c) 2025 ScoreStream Gateway Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
