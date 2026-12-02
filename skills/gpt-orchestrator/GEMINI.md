# 第一次让 GPT 派单给 Gemini

目标：让 Gemini 在自己的 Antigravity 会话中独立算一道题，把答案和它自选的回执码提交到你的 GitHub。GPT 再从提交中读取文件，完成核验。首次配置只做一次。全程使用自己的账号；这条路线使用 Google 网页端 Remote Agents，无需 Gemini API Key。

## 第一步 · 建一个存放任务的仓库

在 GitHub 的 **New repository** 创建自己的仓库，如 `my-gemini-jobs`。勾选 **Add README**，创建后确认默认分支叫 `main`，页面里能看到 README。建议任务仓库设为私有。记下完整的 `用户名/my-gemini-jobs`。本教程的公共仓库只提供工具。

## 第二步 · 把执行端连到同一个仓库

打开 [Google Antigravity](https://antigravity.google.com/)，使用具有 Remote Agents 权限的个人 Google 账号登录。Google 目前列出的资格为个人 AI Pro 或 Ultra，功能分批开放。按官方界面从 **Projects → New Remote Project** 创建远程项目，通过 **Add Resource** 连接 GitHub，选择第一步的仓库，允许远程代理在该仓库的任务分支提交代码。进入远程项目，选定 Gemini 模型。核对输入框上显示的仓库名并记下模型按钮的完整文字。

复制当前**项目**网址。命令行适配器使用 `https://antigravity.google.com/remote?project=项目ID`；取 `project=` 后至下一个 `&` 前的值。若入口没有这个参数，先在 Remote Conversations 中选中项目；仍无法获得时使用下面的工作模式路线并从项目选择器核对仓库。账号没有 Remote Agents 入口时先检查资格。[Google 官方设置说明](https://antigravity.google/docs/remote-agents)

## 第三步 · 选择 GPT 主控

**A · 在 Minis 里使用。** 把已有可调用的 GPT 设为当前会话主模型，在 Minis 管理的浏览器里完成第二步登录。进入 Minis 的 MCP 设置，添加远程 HTTP 服务，命名为 `GitHub`，URL 填 `https://api.githubcopilot.com/mcp/`。通过宿主支持的 OAuth 授权，或在安全配置里设置 Authorization 请求头（Bearer 加自己的令牌）。使用细粒度令牌时限定到第一步仓库，授予 Contents 读写。确保工具列表含 `list_commits`、`get_file_contents`、`create_branch`、`create_or_update_file` 和用于核验改动范围的 `get_commit`。在 Minis 的终端分别执行：

```sh
command -v python3
command -v minis-browser-use
command -v minis-mcp-cli
```

三项都应显示路径。Minis 专用命令来自宿主，普通电脑上仅安装 Python 不会带上这些命令。继续第四步。[Open Minis](https://github.com/OpenMinis/OpenMinis) · [GitHub 官方 MCP 设置](https://github.com/github/github-mcp-server)

**B · 在 ChatGPT 工作模式里使用。** 在能操作浏览器和 GitHub 的会话中，将 GitHub 连接授权到第一步仓库。在该会话能操作的浏览器中打开第二步的项目，完成登录，确认仓库名和模型。安装整个 `skills/gpt-orchestrator` 目录，或让主控读取本仓库的 Skill。将下列指令中的两项替换为自己的值后发给 GPT。这条路线使用宿主浏览器和 GitHub 工具，可以直接跳到第六步核验。

> 按 GPT 统筹模式执行首次桥接。任务仓库是【用户名/仓库】，Antigravity 项目是【我的项目网址】。生成唯一任务编号，从 main 建任务分支，写入包含原题、允许路径、验收条件的任务单。在已登录的官方项目确认仓库与 Gemini 模型后实际发送：请独立计算 317 × 43 − 29，生成六位回执字符串，把编号、整数答案和回执写到该任务分支的 result.json，推送后回复提交 SHA。等 Gemini 完成后，按该 SHA 回读 GitHub，再独立复算并给我会话、提交及文件链接。只用现有额度。

## 第四步 · 在 Minis 安装脚本并验证连接参数

在 Minis 能持久保存文件的终端目录运行以下命令。若宿主没有 git，也可从仓库的 Code → Download ZIP 解压，进入同一个 bridge 目录。脚本只用 Python 标准库，并在 POSIX 环境运行。以下命令均在同一个终端会话中执行。

```sh
git clone https://github.com/yinanan77/gpt-orchestrator.git
cd gpt-orchestrator/skills/gpt-orchestrator/bridge
export BRIDGE_REPO='替换为用户名/任务仓库'
export BRIDGE_PROJECT_ID='替换为第二步的项目ID'
export BRIDGE_MODEL='替换为模型按钮的完整文字'
python3 -m unittest -q test_bridge
python3 minis_gemini_bridge.py validate --contract smoke.json
python3 minis_gemini_bridge.py submit --contract smoke.json --dry-run
```

测试应显示 OK，validate 应显示 `valid: true`。预览时核对目标仓库和任务分支。再让 GPT 用 GitHub MCP 的 list_commits 读取该仓库 main 的最新提交，并用 Minis 浏览器检查已登录的项目。干跑只检查参数，不能验证登录或写权限。若同一仓库已跑过此示例，复制 smoke.json 并换一个新的 task_id，后续命令统一使用该副本。

## 第五步 · 真正发送并等待

```sh
python3 minis_gemini_bridge.py submit --contract smoke.json
python3 minis_gemini_bridge.py status --contract smoke.json
```

submit 创建任务分支和契约快照，再通过官方页面发送。看到 running 时让 GPT 间隔查询同一任务；看到 returned 后继续下一步。请保留当前目录的 .bridge-state，它保存恢复所需的本地记录。不要把该目录发布到仓库。可对主控说：“继续跟进这个任务，直到拿到产物并独立验收。”

## 第六步 · 从 GitHub 读回结果并验收

工作模式路线直接核对 Gemini 回复的 SHA、文件和六位回执。Minis 路线先回收：

```sh
python3 minis_gemini_bridge.py collect --contract smoke.json
python3 - <<'PY'
import json, re
from pathlib import Path
from minis_gemini_bridge import load_and_validate_contract
v = load_and_validate_contract("smoke.json")
root = Path(".bridge-state/collected") / v["task_id"] / "attempt-01"
result = json.loads((root / v["result_snapshot_path"]).read_text())
answer = json.loads((root / "examples/bridge-smoke.json").read_text())
assert result["status"] == "completed"
assert type(answer["answer"]) is int and answer["answer"] == 317 * 43 - 29
assert re.fullmatch(r"[0-9]{6}", answer["receipt"])
print("答案及回执格式通过", answer)
PY
```

确认整数答案为 **13602**，并逐字比对 Gemini 会话中的回执码与 GitHub 文件。保留会话链接和提交 SHA。若 collect 返回 scope_unverified，检查 GitHub 上该分支相对基线的全部文件差异再验收。以后的任务换成自己的目标、允许路径和验收条件即可。

## 卡住时从哪里接续

| 现象 | 下一步 |
|---|---|
| 401、403、仓库不存在或无法推送 | 分别检查 Minis/ChatGPT 的 GitHub 授权和 Antigravity 的仓库授权，两端需指向同一个仓库。确认 main 已初始化、任务分支允许写入。 |
| unexpected_model 或 unexpected_project | 在官方项目页复核当前选择，更新自己的配置，再预览一次。 |
| submit_uncertain 或发送后断开 | 保留任务编号和状态目录，先查原会话标记以及任务分支的 result.json。已领取则继续 status，已提交则 collect，避免重复派单。 |
| 登录验证、额度或远程项目不可用 | 在执行端界面处理登录或权限。有明确额度上限时停在当前记录，恢复额度后续跑。 |
| Gemini 交付有误 | 保留同一 task_id，将 attempt 加一，改写目标和验收条件，使用原状态目录提交。保留上一次结果以便对比。 |

## 图片与完整视频怎样派给 Gemini

1. 将原图和原视频放在主控可读取的位置。部署时把 `bridge_media.py` 和 `minis_gemini_bridge.py` 放在同一目录，沿用已经连接到 Antigravity 项目的 Google 账号及 GitHub 权限。
2. 工作窗口说“派给 Gemini”，附上原文件和任务。主控在本地任务 JSON 中加入 `"attachments": ["素材/照片.jpg", "素材/视频.mp4"]`，相对路径以该 JSON 所在目录为基准。沿用原有 `task_id`、验收条件及允许写入的交付路径。
3. Minis 运行 `python3 bridge/minis_gemini_bridge.py submit --contract task.json`。桥接将原始字节无损封装，自动上传到**当前 Antigravity 项目**的 Resources 后派单。工作模式可用同一桥接模块的 `archives` 生成资源包，在 Project Settings → Add Resource → Upload Files 选择这些包，等资源上传完成后向同项目发送脚本生成的任务。两端使用同一份任务快照和回执格式。
4. 主控运行原有的 `status` 和 `collect --contract task.json`。Gemini 在项目执行环境重组完整文件，核对字节数和 SHA-256，以附件顺序写回 `attachment_receipts`，并回报画面或声音判断。主控独立核对结果。文件抵达和内容分析分别验收。
5. 原件保留在该项目资源中，同项目其他会话也可读取。完成后可在项目设置移除自己的资源。GitHub 快照仅记录附件类型、字节数和摘要。任务描述、交付和分析结果也需要保密时，请使用私有任务仓库。项目已有文件会占用资源配额，每个上传包最多 8 MiB，项目合计最多 50 个文件和 100 MiB。容量不足时报告具体阻塞。

首次测试可用一张自制图及一段带声音的短视频，在问题中隐去标准答案。要求 Gemini 给出图形、画面先后及音轨特征，并核对回传的两个文件摘要。
