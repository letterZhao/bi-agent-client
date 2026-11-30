# BI Skill 组合与按需加载（1.7.0）

1.7.0 将原单体 Skill 拆为四个同级目录。默认安装全部四个，普通 BI 查询以 `bi-query` 为入口；其余正文按用户意图加载。48 个 MCP 工具、鉴权、查询权限、分页、限流和超时行为保持兼容。安装 Skill 不会升级远程服务。

| 目录／名称 | 职责 | 触发示例 |
| --- | --- | --- |
| `bi-query` | 普通取数、候选及公共规则、解释原始结果 | 查询昨天北京时间的日报表 |
| `bi-report-templates` | 可见模板发现、消歧、临时修改、固定口径翻页 | 按我的 ROI 模板查询，只改日期 |
| `bi-ad-analysis` | 经营分析、同期群成熟度、回收及建议 | 比较已成熟 D7 回收，给出复查建议 |
| `bi-error-diagnostics` | 授权错误日志查询、关联标识及诊断边界 | 按 requestId 查看 MCP 错误 |

每个目录有独立 `SKILL.md`，扩展参考只放在自身目录。基础 Skill 保留接口索引、同期指标、权限和维度参考。登记清单 `resources/skill-registry.json` 只列默认入口、依赖和固定文件白名单，不包含任何 Skill 正文，不是客户端自动加载器。客户端发现四个名称／描述不代表已加载四份正文。

## 组合行为

- 普通查询只加载基础 Skill 及本次需要的参考，不提前读全部扩展。
- 模板查询加载模板扩展和基础规则；模板分析额外加载分析扩展，不重复取数。
- 已有足够结果且用户要求只分析时，读取分析规则，不额外发报表请求；模拟结果不能作为真实经营结论。
- 错误诊断复用基础鉴权和安全规则，直接用日志工具，不先查项目或报表。日志权限不代表数据权限，日志不能授权清锁或重试。
- 扩展都仅依赖 `bi-query`，基础入口中的意图路由不是反向依赖。当前任务已加载的规则复用，不往返路由。缺失依赖、同名冲突或版本不匹配时停止该能力。
- 优先用客户端提供的 Skill 发现／调用；本地可读时从当前 Skill 定位同级目录。不能假定所有客户端支持某一种命令，也不能仅安装基础 ZIP 就声称完整功能可用。

## 包与版本

默认交付六个附件：客户端 TAR、四个独立 Skill ZIP、`SHA256SUMS`。文件标签为正式版本 Tag、测试 Tag 或本地完整 SHA，由维护者提供，不猜测尚未发布的下载地址。

```text
bi-agent-client-<LABEL>.tar.gz
bi-query-skill-<LABEL>.zip
bi-report-templates-skill-<LABEL>.zip
bi-ad-analysis-skill-<LABEL>.zip
bi-error-diagnostics-skill-<LABEL>.zip
SHA256SUMS
```

客户端 TAR 内 `.agents/skills/` 下为四个同级目录；每个 ZIP 只含对应名称的一个根目录。各目录的 `release.json` 记录相同 `sourceCommit/serverVersion`、自己的依赖及文件哈希。统一包根清单额外绑定所有文件。公开包另记录公开发行提交；其 `sourceCommit` 仍对应内部实现。不要用统一包根清单覆盖各 Skill 自己的清单。

旧 `bi-query-skill` 文件名保留，但1.7.0起只提供基础查询，不能单独完成模板、分析或诊断。旧单体版本按原清单验证，不用新目录要求重写历史版本或覆盖旧附件。

## 安装到客户端

先校验所有下载文件的 SHA256，再解压客户端 TAR。选择实际运行 Agent 的客户端目录；不是把 Skill 安装到 MCP 容器。

| 客户端 | 用户级根目录 | 项目级根目录 |
| --- | --- | --- |
| Codex | `~/.agents/skills` | 项目 `.agents/skills` |
| Claude Code | `~/.claude/skills` | 项目 `.claude/skills` |
| DeepSeek Harness | `~/.dsh/skills`，自定义 DSH_HOME 时随之调整 | 项目 `.dsh/skills`；已从共享 .agents 发现时不重复装 |
| WorkBuddy | 在技能界面逐个导入四个 ZIP 并启用 | 以客户端实际支持为准，不假定目录复制可替代导入 |

Bash（macOS、Linux、WSL）统一复制示例；路径替换为已校验客户端包的绝对路径。先对四个目录全部预检，再复制，不覆盖已有 Skill：

```bash
(
  set -euo pipefail
  BI_CLIENT_DIR='/absolute/path/to/bi-agent-client'
  BI_SKILLS_ROOT="$HOME/.agents/skills"
  # Claude Code: BI_SKILLS_ROOT="$HOME/.claude/skills"
  # Harness: BI_SKILLS_ROOT="$HOME/.dsh/skills"
  skills=(bi-query bi-report-templates bi-ad-analysis bi-error-diagnostics)
  for skill in "${skills[@]}"; do
    test -f "$BI_CLIENT_DIR/.agents/skills/$skill/SKILL.md"
    test -f "$BI_CLIENT_DIR/.agents/skills/$skill/release.json"
    if [ -e "$BI_SKILLS_ROOT/$skill" ] || [ -L "$BI_SKILLS_ROOT/$skill" ]; then
      printf '目录已存在，请先备份到扫描范围外：%s\n' "$BI_SKILLS_ROOT/$skill"
      exit 1
    fi
  done
  mkdir -p "$BI_SKILLS_ROOT"
  for skill in "${skills[@]}"; do
    cp -R "$BI_CLIENT_DIR/.agents/skills/$skill" "$BI_SKILLS_ROOT/$skill"
  done
)
```

直接从源码安装时来源改为源码根目录，只检查 `SKILL.md`；源码没有打包生成的 `release.json`，应保存管理员提供的固定完整提交及 `resources/skill-registry.json`。不要伪造包清单。从 Git 安装需对同一固定 Tag 的四个 Skill 分别执行现有 CLI 命令，逐一 `--skill <名称>`；不使用无版本源、全仓库通配或自动覆盖参数。

Windows 原生客户端可先分别解压四个 ZIP，再把四个根目录并排放入对应客户端目录，例如 `%USERPROFILE%\.agents\skills\`。WorkBuddy始终按客户端“上传技能”逐个导入 ZIP，不上传 TAR。不要把扩展嵌套在 `bi-query` 目录下，不只复制 `SKILL.md`。

MCP注册与个人凭据沿用[包内安装入口](../README.md)及[兼容指南](client-compatibility.md)。升级先备份四个旧目录到扫描范围之外；发生任何冲突先停止，不保留新旧混合版本。重开新会话，确认四个名称可发现，各清单版本／提交一致。卸载只移除这四个目录和用户指定的BI配置，不删除其他Skill或客户端配置。

## 使用与验收

普通自然语言默认进入 `bi-query`。可显式选择 `$bi-report-templates`／`$bi-ad-analysis`／`$bi-error-diagnostics`（Codex），或 `/bi-report-templates` 等（Claude Code）；Harness与WorkBuddy通过实际技能选择界面或明确名称调用。命令可见不代表跨 Skill 组合已验证。

可复制的提问：

- “列出我能查询的项目，不猜项目代号。”
- “按模板〈我的模板〉查询最近10天，只改日期，不保存模板。”
- “基于刚才的模板结果分析已成熟的D7回收；不要再查询。”
- “使用 bi-ad-analysis，只分析下面已提供的数据，缺失信息标明未验证。”
- “使用 bi-error-diagnostics，查看最近一小时 MCP 错误，只取日志摘要。”

验收分别记录发现、显式调用、自然语言选择、实际正文读取／工具轨迹。纯查询不得读取分析和日志正文；模板分析应读取必要模块；诊断不得发业务请求。客户端无法访问同级目录、禁用技能或无加载轨迹时标记阻塞，不以打包通过代替真实行为验收。四端当前具体结果见1.7.0验收报告，历史版本测试不代表本版通过。
