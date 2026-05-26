# DistWeb Navigator

Distributed Web Resource Index (DistWeb Navigator) 是一个面向技术研究人员、网络架构师与站点可靠性工程师的轻量化外链资源汇总与元数据检索工具。该项目不存储任何实际内容，而是对目标站点进行结构化描述、可访问性探测与分类索引，帮助用户在分布式信息环境中快速定位具有特定技术栈、内容主题或运营特征的外部资源。目标用户包括进行 Web 技术普查的研究者、需要筛选可用第三方接口的开发者，以及关注小众内容生态的数据分析师。DistWeb Navigator 通过静态索引与轻量探测逻辑，解决了多源信息分散、站点可用性未知、内容主题归类模糊三大问题。

## 功能概览

- **递归外链爬取与结构化输出**：对输入域名执行深度可配置的页面解析，提取内部与外部超链接，生成 JSON 与 CSV 格式的邻接关系表。
- **技术栈指纹识别**：通过响应头、HTML meta 标签与常见路径探测，识别目标站点所使用的 Web 服务器、前端框架、分析工具与 CDN 服务商。
- **可访问性时间线记录**：每次探测记录 HTTP 状态码、响应耗时、TLS 协议版本，并生成按小时粒度聚合的可用性报表。
- **主题标签自动推断**：基于页面标题、描述关键词与正文密度分布，采用 TF-IDF 加权与预定义规则库输出 3-5 个主题标签。
- **资源变更订阅接口**：提供基于文件系统哈希的变更检测器，当目标站点的 robots.txt 或 sitemap 发生变化时输出差异通知。
- **批量域名导入与定时巡检**：支持通过文本文件批量导入最多 5000 个域名，并可配置 Cron 风格的定时任务自动执行巡检组。
- **结果导出与 Webhook 转发**：所有探测结果可导出为 Parquet 格式，同时支持将结构化数据通过 HTTP POST 转发至用户自定义的 Webhook 端点。

## 应用场景

1. **第三方 API 网关的健康预检**：微服务架构中的网关开发者在集成外部数据接口前，使用 DistWeb Navigator 对候选域名执行为期 72 小时的周期性探测，过滤掉平均响应时间超过 2000ms 或出现 TLS 握手失败的站点。
2. **小众内容生态的聚合分析**：数字人文研究方向的学者需要收集特定垂直领域（例如独立咖啡博客、区域手工艺展示页）的站点元数据，通过本工具批量导入种子 URL 后获得主题标签分布与互链网络图。
3. **运维侧的外部依赖清单审计**：企业基础设施团队维护一份服务所依赖的所有外部域名白皮书，利用本工具每周自动生成各站点的证书过期时间、HTTP 协议降级风险以及 robots.txt 变更报告。
4. **开源情报的初始筛选**：网络安全分析团队对一批新获取的域名列表进行快速摸底，通过技术栈指纹识别功能筛选出使用已过时 Web 服务器版本（如 Apache 2.2）或包含特定分析脚本站点进行后续深入分析。

## 快速开始

```bash
# 从 GitHub 克隆项目仓库
git clone https://github.com/distweb-navigator/index-core.git
cd index-core

# 安装 Python 依赖（推荐使用虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 执行单域名快速扫描（示例：对 sitebloom.cc 进行基础探测）
./dnavigator.py scan --domain sitebloom.cc --output ./reports/
```

## 安装要求

| 依赖 | 必需 | 说明 |
|---|---|---|
| Python 3.9+ | 是 | 核心运行时，需支持 asyncio 与 dataclasses |
| aiohttp 3.8+ | 是 | 异步 HTTP 客户端库，用于并发请求与连接池管理 |
| lxml 4.9+ | 是 | 高性能 HTML/XML 解析器，用于链接提取与 DOM 结构分析 |
| uvloop 0.17+ | 否 | 替代事件循环，可提升高并发场景下约 15% 吞吐量（仅 Linux） |
| hiredis 2.0+ | 否 | 若启用 Redis 变更存储后端，用于加速协议解析 |
| parquet-tools 1.0+ | 否 | 可选工具，用于查看生成的 Parquet 格式报告文件内容 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 操作手册 | docs/usage/cli-commands.md | 如何执行单次扫描、批量导入、配置定时任务以及解释每个输出字段的含义 |
| 配置参考 | docs/config/probe-profiles.md | 每个探测参数（超时、重试、用户代理轮换）的默认值与调优指南，以及如何定义自定义技术栈指纹规则 |
| 架构设计 | docs/architecture/webhook-integration.md | Webhook 转发的数据契约格式、重试策略与幂等性保证，以及如何自建接收端 |
| 故障排查 | docs/troubleshooting/ssl-errors.md | 处理 TLS 版本不兼容、自签名证书、以及特定域名（如某些老旧 .org 站点）握手失败的常见方案 |

## 资源列表

本项目为外部资源汇总站，所有实际内容均托管于原始域名。下方列表按主题域整理收录的 URL。

**技术实验与沙箱环境**
- jswater.org

**行业分析与评测内容**
- realrcreviews.com

**区域信息与垂直门户**
- szeyes.com

**商业品牌与主题站点**
- fooklamcoffee.com

**综合性技术资源索引（项目自身核心演示域）**
- sitebloom.cc

## 项目结构

```
distweb-navigator/
├── dnavigator.py              # CLI 入口，集成 argparse 与子命令
├── requirements.txt           # 生产环境依赖锁定（Python 包及版本下限）
├── config/
│   ├── default.yaml           # 默认探测参数（并发度=50，超时=30s，最大递归深度=2）
│   └── user_agents.txt        # 轮换使用的 32 条真实浏览器 UA 字符串
├── core/
│   ├── fetcher.py             # 异步 HTTP 获取器，含重试与 SSL 上下文定制
│   ├── parser.py              # lxml 封装，提取链接与文本元数据
│   └── fingerprint.py         # 技术栈识别模块（匹配响应头与路径特征）
├── storage/
│   ├── local_writer.py        # 将探测结果写入 JSON Lines 与 Parquet
│   └── webhook_sender.py      # 异步队列 + 指数退避重试的 Webhook 转发器
├── scheduler/
│   ├── cron_loader.py         # 解析用户定义的定时任务表（cron 表达式）
│   └── task_runner.py         # 调用 subprocess 或直接导入执行扫描函数
└── reports/                   # 默认输出目录（.gitignore 忽略，运行时创建）
    └── example_output.json
```

## 贡献指南

1. **问题报告与功能提议**：在 GitHub Issues 页面新建议题，使用提供的模板标记 `[Bug]` 或 `[Proposal]`。如果涉及新增探测指纹（例如识别新的前端框架），请附上至少两个真实站点的响应样本。
2. **代码贡献流程**：派生项目仓库，在 `develop` 分支基础上新建 `feature/` 前缀分支，确保通过现有的单元测试（位于 `tests/` 目录）并添加针对新功能的测试用例。提交信息遵循 Conventional Commits 规范（例如 `feat(fingerprint): add Vue 3 probe rule`）。
3. **文档与示例完善**：修正文档中的拼写错误、补充命令行示例的输出截图，或在 `docs/usage/` 下新增某类特殊部署环境（如纯内网无公网 DNS）的配置说明。所有文档需使用标准 Markdown 并保留中文表述。
4. **新资源链接提名**：若希望将某个长期稳定且有技术参考价值的站点加入本项目的默认演示列表，请在 Discussions 中的「Resource Nominations」类别下提交提名，说明该站点的技术特性与推荐理由。

## 常见问题

**Q: 为什么扫描某些站点时返回的链接数量远少于浏览器开发者工具中看到的请求？**

A: DistWeb Navigator 默认只解析 HTML 文档中通过 `<a href="...">` 声明的超链接，不执行 JavaScript 代码。对于大量使用客户端路由（例如 React Router 或 Vue Router 的 history 模式）的单页应用，动态生成的 DOM 中的链接不会被捕获。如需处理这类场景，建议配置 `--render-javascript` 标志启用基于 Playwright 的渲染后端（该功能标记为实验性，会增加资源消耗与扫描时长）。

**Q: 如何避免我的扫描行为被目标站点封禁？**

A: 工具默认启用用户代理轮换与请求间隔随机抖动（基础延时 200ms 至 800ms）。此外，可在配置文件中启用 `politeness.policy = "strict"` 模式，该模式会遵守目标站点的 `robots.txt` 中的 `Crawl-delay` 指令，并自动跳过 `Disallow` 规则所覆盖的路径。强烈建议在批量扫描前通过 `--dry-run` 参数生成预览报告，评估请求频率。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:55
