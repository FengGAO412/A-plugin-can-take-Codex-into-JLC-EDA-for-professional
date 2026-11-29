# 嘉立创EDA Codex Bridge

让 Codex 通过嘉立创EDA专业版扩展 API，读取工程、检查原理图与 PCB，并执行可回读验证的设计操作。

本项目将 **本地 MCP 服务、EDA 网关扩展和 API Skill** 组合在一起，面向希望使用自然语言辅助电子设计的开发者，也可作为 MCP 与 EDA 扩展集成的参考。

> 社区集成项目，与嘉立创及 OpenAI 不存在官方隶属关系。实际可执行的操作取决于 EDA 版本、运行时 API、文档状态和权限。

## 功能

- **工程上下文**：读取当前工程、活动文档、板、原理图页和 PCB 信息。
- **设计检查**：检查原理图网络标记、重复标记和连线顶点的网络冲突，统计 PCB 图元，并按需运行 ERC/DRC。
- **API 能力检测**：检查常用接口是否存在，并对部分方法进行只读探测，帮助识别文档与运行时的差异。
- **PCB 器件查询**：分页列出器件，支持按位号过滤，以及按需读取焊盘编号、网络和坐标。
- **设计操作与回读**：执行扩展 API 代码，支持目标守卫及独立的操作后验证。
- **PCB 状态维护**：请求飞线重算，按需保存并重新打开 PCB；尝试铺铜重建并报告接口结果和人工操作需求。
- **多窗口与重连处理**：列出和选择连接窗口，拒绝向已断开的旧窗口继续执行操作。
- **精简输出**：提供结构化摘要、检索片段和输出预算，减少不必要的上下文占用。

当前版本为 **0.1.1**。项目延续了[上一代版本](https://github.com/FengGAO412/A-plugin-can-take-Codex-into-JLC-EDA-for-professional)的桥接方案，在其公开文档所列工具基础上新增 `get_capabilities`、`list_components`、`refresh_pcb` 和 `rebuild_copper`，并为 `execute` 增加 `verifyCode` 回读验证。

## 工作原理

```text
Codex
  │ MCP / stdio
  ▼
本地 MCP 服务
  │ HTTP / WebSocket
  │ 127.0.0.1:49620–49629
  ▼
Run API Gateway 扩展
  │ 嘉立创EDA扩展 API
  ▼
当前工程、原理图与 PCB
```

首次调用状态、窗口或设计工具时，MCP 服务会发现已有桥接，或在本机创建桥接。EDA 网关扩展扫描上述端口并连接，多个本地 Codex 进程可以复用桥接。

模型和账号由用户的 Codex 环境提供，插件本身不提供模型服务。

## 环境要求

| 项目 | 要求或已记录的版本 |
| --- | --- |
| 操作系统 | 安装流程面向 Windows，其他平台尚未验证 |
| Codex | 支持本地插件和 MCP；使用下文命令时还需提供 `codex` CLI |
| 嘉立创EDA | 专业版 V3 桌面客户端；此前验证版本为 `3.2.149.88089769` |
| 扩展 API | 当前资料包含 `0.2.53` 类型快照；接口仍需检查运行时可用性 |
| 网关扩展 | 随包提供 `run-api-gateway_v1.0.5.eext`，扩展声明要求 EDA `~3.2.0` |
| Node.js | 18 或更高版本；日常使用建议安装仍受维护的 LTS 版本 |
| npm | 安装源码依赖、重新构建和运行完整测试时需要 |

已记录的验证环境不代表对所有版本的兼容性保证。

## 安装

### 1. 获取项目并定位插件目录

下载并解压源码，或克隆发布本版本的仓库。

**下文 PowerShell 命令均在插件目录执行**，即同时包含 `package.json`、`.mcp.json`、`.codex-plugin/`、`server/` 和 `skills/` 的目录。请保留隐藏文件和目录。

```powershell
node --version
npm --version
codex --version
```

Codex 启动的环境也需要能够找到 `node`。安装 Node.js 或修改 PATH 后，重新启动 Codex。

当前目录已包含打包后的 `server/server.mjs`，直接使用该产物通常无需安装 npm 依赖。重新构建时执行：

```powershell
npm ci
npm run build
```

### 2. 注册并安装 Codex 插件

当前源码目录包含插件清单，未附带上一代 README 提到的市场配置或安装脚本。首次安装时，在插件目录创建本地市场配置；若已有该配置文件，请合并条目，避免覆盖：

```powershell
New-Item -ItemType Directory -Force -Path .\.agents\plugins | Out-Null

@'
{
  "name": "jlceda-local",
  "plugins": [
    {
      "name": "jlceda-codex-bridge",
      "source": {
        "source": "local",
        "path": "./"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "DeveloperTools"
    }
  ]
}
'@ | Set-Content -LiteralPath .\.agents\plugins\marketplace.json -Encoding ascii

codex plugin marketplace add (Get-Location).Path
codex plugin add jlceda-codex-bridge@jlceda-local
```

这里的 `./` 指向插件目录本身，市场名需与安装命令一致。该 JSON 只含 ASCII 字符，使用 `ascii` 编码可避免旧版 Windows PowerShell 写入 UTF-8 BOM。

如果当前 CLI 没有 `plugin add` 子命令，添加市场后重新启动桌面客户端，在插件目录中选择 `jlceda-local` 来源，安装并启用 **嘉立创EDA Codex Bridge**。安装后新建聊天加载工具和 Skill。

市场配置格式参考 [OpenAI 插件打包文档](https://developers.openai.com/plugins/build/plugins)。

### 3. 安装 EDA 网关扩展

1. 启动嘉立创EDA专业版。
2. 打开 **高级 → 扩展管理器 → 导入**。
3. 选择插件目录中的 `assets/run-api-gateway_v1.0.5.eext`。
4. 启用扩展，并按客户端提示允许“外部交互”权限。
5. 重启 EDA，打开需要操作的工程及原理图页或 PCB。

Codex 插件和 EDA 网关扩展都安装后，才能建立完整连接。

### 4. 配置 EDA 程序路径

`launch` 通过环境变量 `JLCEDA_PRO_EXE` 定位 EDA 程序。源码中的回退路径为开发者本机路径，其他电脑需要按实际安装位置配置。

以下路径仅为示例：

```powershell
[Environment]::SetEnvironmentVariable(
    "JLCEDA_PRO_EXE",
    "C:\Program Files\LCEDA-Pro\lceda-pro.exe",
    "User"
)
```

设置后重新启动 Codex。该变量用于程序路径检查和启动；手动打开的 EDA 窗口仍通过网关连接。

### 5. 验证连接

在新聊天中输入：

> 检查嘉立创EDA桥接状态，列出已连接窗口，读取当前工程和活动文档，再检查运行时 API 能力。不要修改设计。

首次创建桥接后，需要等待网关扫描并连接。连接成功后，应能获取窗口及活动文档信息；多个窗口同时连接时，先明确选择目标。

## 使用示例

| 场景 | 可以直接发送给 Codex 的指令 |
| --- | --- |
| 查看工程 | 读取当前工程、活动文档类型、原理图页和 PCB 列表，不要修改。 |
| 原理图检查 | 检查当前原理图的网络标记、重复标记和 ERC，解释主要问题。 |
| PCB 检查 | 统计当前 PCB 的器件、走线、过孔和铺铜，运行 DRC 并解释结果。 |
| 器件与焊盘 | 列出 U1、C4、C5 的位置、焊盘编号及网络，先检查相关 API 是否可用。 |
| API 检索 | 查询创建网络端口的 API，核对参数、返回值和坐标单位。 |
| 修改设计 | 读取选中走线的网络和宽度，确认目标后改为 10 mil，使用回读验证实际宽度。 |
| 铺铜检查 | 尝试重建当前 PCB 的铺铜，报告每个区域的结果及仍需手动完成的步骤。 |

推荐流程为：**读取上下文 → 检查能力 → 查询相关对象/API → 执行操作 → 回读验证 → 复核规则检查**。

## MCP 工具

| 工具 | 用途 |
| --- | --- |
| `status` | 发现或启动桥接，报告连接、程序路径和网关包状态 |
| `launch` | 启动配置的嘉立创EDA程序 |
| `list_windows` | 列出通过网关连接的 EDA 窗口 |
| `select_window` | 选择后续操作的目标窗口 |
| `get_context` | 读取工程和活动文档，默认返回精简摘要 |
| `get_capabilities` | 只读检查常用 API，并对部分方法进行安全探测 |
| `inspect_design` | 检查当前原理图或 PCB，按需运行 ERC/DRC |
| `list_components` | 分页查询 PCB 器件，支持位号过滤和焊盘信息 |
| `search_api` | 检索随包 API、类型、指南和文件格式资料 |
| `execute` | 执行扩展 API 代码，支持目标守卫与 `verifyCode` |
| `refresh_pcb` | 请求软刷新，或显式保存、关闭并重新打开当前 PCB |
| `rebuild_copper` | 尝试铺铜重建，报告逐区域结果、填充信息及人工重建需求 |
| `request_status` | 在本 MCP 进程拥有桥接时查询请求状态与迟到结果 |

### 查询与输出

- `list_components` 默认每页 10 个器件，最多 25 个。位号过滤为精确匹配；完整清单需跟随 `nextOffset` 翻页，直到 `hasMore: false`；需要焊盘信息时设置 `includePads: true`。
- `search_api` 支持 `api`、`format`、`guide`、`all` 范围和 `pathPrefix` 过滤，默认最多返回 8 个检索片段。
- 输出会限制数组、字符串、对象深度和总字符数。出现 `truncated: true` 时，应缩小范围或继续分页；`outputMode: "full"` 仍受字符预算约束。
- 方法存在不代表已经实现，也不代表修改一定生效。以运行时结果和操作后回读为准。

### 执行与验证

`execute.code` 是在 EDA 内运行的 `async function(eda) { ... }` 函数体。对异步 API 使用 `await`，并通过 `return` 返回可 JSON 序列化的结果。

修改时应传入来自 `get_context` 的 `guard.projectUuid`、`guard.documentUuid` 和 `guard.documentType`，避免在错误文档执行。文档类型 `1` 为原理图页，`3` 为 PCB；`refresh_pcb` 和 `rebuild_copper` 强制要求完整 PCB 守卫。

可选的 `verifyCode` 在操作后独立运行，并再次检查目标守卫。它必须重新读取实际状态，返回含布尔字段 `ok` 的对象，例如：

```javascript
return { ok: actualNet === expectedNet, actualNet };
```

其中变量需在验证代码内定义，不能依赖操作代码的局部变量。验证失败时，响应保留操作和验证结果，并报告 `success: false`、`outcome: "verification_failed"` 和 `mutationMayHaveCompleted: true`。这表示修改可能已经完成，应先检查设计再决定后续操作。

### PCB 刷新与铺铜

`refresh_pcb` 默认请求飞线重算，不能保证 DRC 已使用最新计算状态。设置 `reloadDocument: true` 会先保存，再关闭并重新打开同一 PCB；保存失败时停止。此模式需明确授权，且可能重置撤销历史和编辑器状态。

`rebuild_copper` 会尝试运行时支持的接口并返回诊断。当前实现对非空铺铜列表仍返回 `freshness_unverified` 和人工重建提示；现有或新观察到的填充都不能单独证明本次重建已完成。请按工具提示在对应 PCB 窗口按 **Shift+B**，随后复核填充与 DRC。

### 超时与重连

支持超时配置的操作允许设置 `timeoutMs: 5000–120000`。超时只表示未及时收到响应，**不会取消已经发往 EDA 的操作**。

本 MCP 进程拥有桥接时，可用返回的 `requestId` 调用 `request_status`；复用其他进程桥接的代理模式不支持查询其请求历史。超时、验证失败或连接中断后，先回读设计状态，避免重复执行修改。

旧窗口断开后，重新列出窗口、确认目标并读取上下文。窗口 ID 变化本身不能证明仍是同一工程和文档。

## 操作与数据边界

- API 操作可能直接修改设计，目标守卫和回读验证不提供事务或自动回滚。修改前请保存工程。
- `.mcp.json` 为 `launch`、`select_window`、`execute`、`refresh_pcb` 和 `rebuild_copper` 配置了审批提示；实际审批行为由客户端版本和设置决定。
- 桥接仅监听 `127.0.0.1`，当前没有独立身份认证或 Origin 校验，其他本机进程可能访问。请在可信本机环境使用，不要将端口转发到外部网络。
- 工具结果会交给 Codex 处理，本地桥接不等于模型离线运行。使用前确认设计资料适合进入所选 AI 服务。
- 检查范围取决于 API 和当前规则配置。投板前仍需人工审查；外部布线规划应另行检查铜间距及全部过孔的孔间距，包括同网络过孔。

## 项目结构

```text
jlceda-codex-bridge/
├── .codex-plugin/plugin.json      # 插件元数据
├── .mcp.json                     # MCP 启动与工具审批配置
├── assets/                       # EDA 网关扩展及原始许可
├── scripts/live-smoke.mjs         # 真实 EDA 连接检查
├── server/server.mjs             # 已打包的 MCP 服务
├── skills/easyeda-api/            # 操作 Skill、API 参考及格式资料
├── src/
│   ├── mcp-server.mjs             # MCP 工具与本地桥接
│   ├── bridge-transport.mjs       # 端口绑定与目标窗口解析
│   ├── core.mjs                   # 检索、输出预算和目标守卫
│   └── eda-runtime.mjs            # 能力探测、器件查询、刷新和验证
├── test/                         # 自动化测试
├── package.json
├── package-lock.json
├── LICENSE
├── THIRD_PARTY_NOTICES.md
└── README.md
```

安装步骤创建的 `.agents/plugins/marketplace.json` 是本地市场配置，不是当前目录预置的文件。

## 开发与测试

在插件目录执行：

```powershell
npm ci
npm run build
npm test
```

构建使用 esbuild，将源码及运行依赖打包到 `server/server.mjs`。自动化测试覆盖检索、输出裁剪、目标守卫、端口与窗口解析、运行时操作和 MCP 基础调用，不要求真实 EDA 连接。

验证真实 EDA 连接：

```powershell
npm run test:live
```

运行前启用网关，并打开原理图页或 PCB。该脚本读取上下文、API 能力和设计摘要，PCB 下还会查询一页器件；不会执行设计修改。没有窗口连接时会报告 `skipped: true`，跳过不能视为连接验证通过。

修改源码后重新构建，并通过客户端重新安装或刷新插件，再新建聊天。Codex 加载的是插件安装副本，单独修改源码不代表当前聊天已使用新版本。

## 常见问题

| 问题 | 排查方法 |
| --- | --- |
| 找不到插件工具 | 确认插件已安装并启用，新建聊天；检查 MCP 日志及 Codex 环境中的 `node` |
| 添加市场失败 | 确认执行目录正确，且存在 `.agents/plugins/marketplace.json`；插件目录本身不会自动生成市场配置 |
| 桥接运行但没有窗口 | 确认网关已导入、启用并获得外部交互权限，重启 EDA 后等待连接 |
| `executableFound: false` | 检查 `JLCEDA_PRO_EXE`；它影响自动启动，不能据此单独判断网关是否已连接 |
| 多窗口或旧窗口断开 | 使用 `list_windows` 和 `select_window` 确认目标，再调用 `get_context` |
| API 缺失或 `Not implemented` | 结合 `search_api` 和 `get_capabilities` 核对运行时支持，避免猜测接口 |
| 修改后 DRC 结果可疑 | 先回读图元，检查计算状态，按需刷新并重新检查 |
| 修改超时或验证失败 | 先查询请求状态或回读设计，确认是否已完成，再决定是否重试 |

## 贡献

欢迎通过 Issue 或 Pull Request 改进兼容性、文档和测试。报告问题时请提供操作系统、Codex、Node.js、EDA 和网关版本，以及复现步骤、预期结果、实际结果和脱敏日志。

请勿提交账号凭据、访问令牌或未经授权的设计文件。

## 许可证与第三方来源

本项目原创桥接代码与自编 Skill 指令采用 **Apache License 2.0**，见 [LICENSE](LICENSE)。第三方材料分别适用原始许可，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

- [easyeda/eext-run-api-gateway](https://github.com/easyeda/eext-run-api-gateway)：官方网关扩展，原始许可保留在 `assets/run-api-gateway-LICENSE.txt`。
- [easyeda/easyeda-api-skill](https://github.com/easyeda/easyeda-api-skill)：API 参考、指南和格式资料来源，上游 Skill 声明采用 MIT。
- [嘉立创EDA扩展 API 文档](https://prodocs.lceda.cn/cn/api/guide/)：官方接口说明。

**当前第三方声明仍记录两项发布前待处理内容**：部分参考资料的具体授权范围尚未逐项确认；`skills/easyeda-api/references/local/api-types-0.2.53.d.ts` 为客户端类型快照，尚无已确认的再分发依据。发布者应按第三方声明处理这些材料，排除未确认内容，或替换为许可明确的官方发行文件并保留原始许可。仓库的 Apache-2.0 声明不覆盖这些待确认材料。

感谢嘉立创EDA团队公开扩展 API、网关及相关资料，也感谢 MCP 生态的开源贡献者。
