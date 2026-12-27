# 学生免费认证助手

**free-student-credentials** 是一个中文 Codex Skill，帮学生按专业找课，查清从报名到拿证一共要花多少钱，并在结课后找到官方证书或数字徽章。

比如你想学交互设计，只有一个周末，还需要一份能放进作品集的 PDF。你可以直接问：

> 使用 $free-student-credentials，帮我找 3 门适合视觉传达学生的 UX 入门课。总学习时间控制在 6 小时内，考试、发证和下载 PDF 都要免费。给我官网依据和一个能做进作品集的小项目。

## 能帮你做什么

| 你遇到的问题 | 助手会怎么做 |
| --- | --- |
| 课程写着免费，领证要花钱吗？ | 分别核对学习、必需考试、发证、PDF 下载四项费用。单列免费旁听、绑卡试用和待审批资助，证据不足时标注“待核实”。 |
| 同类课程太多，先学哪门？ | 结合专业、目标岗位、语言、地区和可用时间，比较发证方、合格条件、凭证形式和作品集用途。 |
| 英文或日文课程看不懂？ | 翻译课程要求，解释概念，定位案例页码，提供模拟练习和错题分析。 |
| 学到一半，怎么接着学？ | 重新核对课程页面，列出已完成项、最后确认的成绩和下一步，避免重复报名或提交。 |
| 进度到了 100%，为什么还没证书？ | 分开检查单课成绩、整个学习计划、发证状态和领取入口，定位缺少的步骤。 |
| 只下载到一张徽章图片？ | 查找官方证书 PDF 和验证链接。能打开文件时，再核对姓名、课程名、发证方和日期。 |

## 安装

需要能加载本地 Skill 的 Codex。以下方式任选一种。安装目录遵循 [Codex 官方 Skills 文档](https://developers.openai.com/codex/skills/)。

### 方式一 · 下载 ZIP，无需 Git

1. [下载仓库 ZIP](https://github.com/Ledas-as/free-student-credentials/archive/refs/heads/main.zip) 并解压。
2. 找到直接包含 `SKILL.md` 和 `agents` 的文件夹，将它改名为 `free-student-credentials`。
3. 把整个文件夹放入下表对应的目录。若目录不存在，先创建它。

| 系统 | 存放目录 | 快速打开 |
| --- | --- | --- |
| macOS | `~/.agents/skills/` | 在访达按 `⌘ Shift G`，粘贴路径 |
| Windows | `%USERPROFILE%\.agents\skills\` | 将路径粘贴到文件资源管理器地址栏 |
| Linux | `~/.agents/skills/` | 在文件管理器中输入路径 |

安装后检查目录层级。以 macOS 为例，主文件应位于 `~/.agents/skills/free-student-credentials/SKILL.md`。如果中间还多了一层 `free-student-credentials-main`，请把内层文件夹移出来。

### 方式二 · 使用 Git

**macOS / Linux**

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Ledas-as/free-student-credentials.git "$HOME/.agents/skills/free-student-credentials"
```

**Windows PowerShell**

```powershell
$skillsDir = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
git clone https://github.com/Ledas-as/free-student-credentials.git (Join-Path $skillsDir "free-student-credentials")
```

只想给一个项目使用时，把仓库放在该项目的 `.agents/skills/free-student-credentials/` 下即可。

### 检查安装

在 Codex 新对话中输入下面这句话。如果找不到 Skill，先检查目录层级，再重启 Codex。

```text
使用 $free-student-credentials，告诉我你会核对哪四项费用。只做说明，不登录、不报名。
```

## 使用示例

按你现在的进度选一句，把课程名、时间和目标换成自己的。已有课程链接时可以直接附上。

**选课 · 设计方向**

> 使用 $free-student-credentials，我已经学过 Canva 基础，想补排版和信息层级。帮我比较两门能免费拿证的课程，各配一个海报改版练习。先别报名。

**续学 · 找出遗漏的必修项**

> 使用 $free-student-credentials，我的 IBM SkillsBuild 单课显示完成，总计划却停在 90%。帮我核对还有哪项没完成，保留已经通过的成绩。

**领证 · 区分徽章与 PDF**

> 使用 $free-student-credentials，帮我检查 Credly 上的 IBM 用户体验设计基础徽章。如果已经颁发，帮我下载官方 PDF 并核对英文姓名，不要发布到社交平台。

**复习 · 看懂外语课程**

> 使用 $free-student-credentials，帮我翻译这门 gacco 课程的合格条件，把截止时间换成北京时间，再根据课程内容给我出 5 道模拟题。

## 平台与核查重点

| 官方入口 | 重点检查 |
| --- | --- |
| [Canva Design School](https://www.canva.com/design-school/) | 当前课程自己的证书标记、认证考试和个人认证区。推荐课程上的标签只适用于对应课程。 |
| [IBM SkillsBuild · 用户体验设计基础](https://skills.yourlearning.ibm.com/activity/PLAN-3749C72117E2) | 完整学习计划里的必修课、准备任务、领取提醒和进度同步。 |
| [Credly](https://www.credly.com/) | 发证方、关联邮箱、待接受徽章，以及分享菜单里的 Download Certificate 和 Download Badge。 |
| [gacco](https://gacco.org/) | 当期修了条件、各题提交状态、截止时间和修了証发放日期。 |

这些入口用于查找和核验。课程开放范围、费用和发证条件可能变化，具体以当期官方页面为准。

## 使用边界与隐私

- 核验最新费用需要联网。查看个人进度、报名或下载需要相应的浏览器权限和登录状态。没有浏览器访问权限时，可以提供遮住个人信息的截图或课程说明。
- 需要独立完成的考试和作业由学生本人作答、提交。助手可以讲解知识点和提供模拟练习。最终成绩和发证由平台决定。
- 密码、验证码请在官方页面输入。不要把个人证书、登录信息或带临时令牌的链接发到公开 Issue。
- 遇到付款或绑卡会先停下确认。未经授权不会公开徽章、修改分享设置或向外发送文件。

## 仓库文件

- [SKILL.md](./SKILL.md) — 课程筛选、学习协助、进度核对与证书领取流程。
- [agents/openai.yaml](./agents/openai.yaml) — Codex 中显示的名称、简介和默认提示语。
