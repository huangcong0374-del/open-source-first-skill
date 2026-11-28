# Open-Source First for Codex

给 Codex 一个产品想法或一项跨模块开发需求，它会先梳理整个项目，再按依赖顺序拆成可独立验收的子任务。每项开工前单独搜 GitHub，判断哪些现成方案值得复用，然后实现和测试。测试通过后接着做下一项，最后从项目的正常入口做一次整体验收。

## 安装到 Codex

需要本机已安装 Git 和 Codex。任选下面一组命令，把技能装到当前用户的技能目录。

**Windows PowerShell**

```powershell
$skillsDir = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
git clone https://github.com/huangcong0374-del/open-source-first-skill.git (Join-Path $skillsDir 'open-source-first')
```

**macOS 或 Linux**

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/huangcong0374-del/open-source-first-skill.git "$HOME/.agents/skills/open-source-first"
```

安装完成后，`~/.agents/skills/open-source-first/` 里应有 `SKILL.md` 和 `references/`。只想在一个项目里使用时，把同一个技能目录放到项目根目录的 `.agents/skills/` 下。安装后在新会话里试用，若技能仍未出现，重启 Codex。 [Codex 技能目录说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 自动触发

直接描述你想做的东西即可。任务匹配 [SKILL.md](SKILL.md) 的描述时，Codex 可以自动选用技能。搭建新项目、实现需要拆分的大功能、跨模块开发，以及明确要求先搜 GitHub 再实现，都符合这个技能的使用场景。简单修改、解释和仅做规划按当次请求处理。 [Codex 技能触发说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

如果希望把它设为跨项目的开发偏好，可以在 `~/.codex/AGENTS.md` 中追加下面这段。自定义了 `CODEX_HOME` 时，使用该目录里的 `AGENTS.md`。 [Codex 全局指令说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md#create-global-guidance)

```markdown
当我请你根据产品想法搭建新项目，或实现需要拆成多个可独立验收子任务的功能时，默认读取并遵循 `~/.agents/skills/open-source-first/SKILL.md`。我明确要求先搜 GitHub 再实现时，也使用这个技能。简单修改、解释、仅做规划，或我明确要求跳过外部搜索时，按当次请求的范围处理。
```

逐项检索需要会话能访问 GitHub 搜索或网页搜索。本地 Codex CLI 可用 `codex --search` 启用实时网页搜索。 [Codex CLI 命令参考](https://developers.openai.com/codex/cli/reference)

## 一次实际运行

在一个空目录打开 Codex，输入这段需求：

> 请从空目录做一个 Python 命令行读书清单。它需要能新增书目、在本地保存并列出书目，也要能从已保存的数据按阅读状态汇总并导出 CSV。用 Python 标准库就好。请交付能直接运行的程序和自动化测试，所有改动都放在当前目录。

这次运行配置了全局 `AGENTS.md` 规则，并启用了实时搜索。需求里没有写技能名，也没有提 GitHub。Codex 读取了全局技能，先搜索同类项目，随后用 `argparse` 和 SQLite 完成了两项工作。

| 子任务 | 实际执行顺序 |
| --- | --- |
| 新增、保存和列出书目 | 搜索 GitHub 上的命令行和 SQLite 实现 → 写程序和测试 → 4 项测试通过 |
| 按阅读状态汇总并导出 CSV | 第一项通过后自动针对汇总和导出再次搜索 GitHub → 实现功能 → 10 项测试通过 |

最后一次命令行冒烟测试跑通了新增、列表、状态汇总和 CSV 导出。两项工作在同一个 Codex 会话里连续完成，中间没有追加指令。

## 和原版的区别

这个版本基于 huguangyu666 的 Open-Source First，沿用了先调研、优先复用以及标注来源和许可证的做法。[原版仓库](https://github.com/huguangyu666/open-source-first-skill)

| 环节 | 原版 | 本仓库 |
| --- | --- | --- |
| 开工前 | 非琐碎任务先查本地工程和开源生态，给出选型建议 | 先梳理整个项目的交付目标，再拆成有依赖关系、可独立验收的子任务 |
| 搜索时机 | 按组件、特效或系统选型等场景查资料 | 全局调研一轮，每个子任务开工前再单独搜 GitHub |
| 实现后 | 测试与后续推进由宿主安排 | 每项都验证，测试通过后自动做下一项，最后整体验收 |

原版的组件选型、Shader 移植、产品级开源替代方案和搜索手册保存在 [references/](references/)，保留了[原作者的许可证和版权声明](references/LICENSE)。本仓库新增内容采用 [MIT 许可证](LICENSE)。
