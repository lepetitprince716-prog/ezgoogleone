# ezgoogleone

[English README](README.md)

Gemini 网页版、Google AI Studio、Gemini API 和 Google Colab 的命令行工具，附带给编程 agent 用的技能。非官方项目，与 Google 无关。

| 工具 | 用来做什么 | 需要什么 |
| --- | --- | --- |
| `gemini-web` | Gemini 网页版对话，以及要跑 4 到 10 分钟的 Deep Research 报告 | Bun，已登录 Google 的 ego lite |
| `aistudio` | AI Studio 对话，支持长上下文、文件、YouTube 链接和 JSON Schema；生图、语音、Build `.zip` 导出。不需要 API key | Bun，已登录 Google 的 ego lite |
| `gemini-api` | 用 Gemini API 生成文本和 JSON、联网搜索、是非/多选/打分判断、批处理 | Python，`GEMINI_API_KEY` |
| `colab-kit` | 在 Google Colab 的 GPU 和 TPU（`A100`、`L4`、`T4`、`H100`）上跑脚本 | Python，`google-colab-cli`，`gcloud` |

`gemini-web` 和 `aistudio` 在你自己登录好的浏览器里操作网页，Google 改版后可能失效。它们不会读取或输入密码。这个浏览器是 [ego lite](https://lite.ego.app/)，自带它们要用的 `ego-browser` 命令。`gemini-api` 和 `colab-kit` 用的是官方 API。四个工具都受 Google 服务条款和频率限制约束。

## 安装

### 1. 克隆并加入 `PATH`

```bash
git clone https://github.com/lepetitprince716-prog/ezgoogleone.git
cd ezgoogleone
export PATH="$PWD/bin:$PATH"
```

或者软链到 `~/.local/bin/`：

```bash
mkdir -p ~/.local/bin
ln -sf "$PWD/bin/"{ezgoogleone,gemini-web,aistudio,gemini-api,colab-kit} ~/.local/bin/
```

### 2. 检查环境

```bash
ezgoogleone doctor
```

只装你要用的：
- **`gemini-web` / `aistudio`**：安装 [Bun](https://bun.sh)（`>= 1.1`）和 [ego lite](https://lite.ego.app/)。在 ego lite 里登录 Google 账号，并用 `command -v ego-browser` 确认能找到这个命令。`aistudio build-export` 还需要 `unzip`。
- **`gemini-api`**：Python `>= 3.10`，设置 `GEMINI_API_KEY`（或写入 `~/.config/gemini-api/api_key`），不需要装 pip 包。
- **`colab-kit`**：Python `>= 3.10`，安装 `google-colab-cli`（`uv tool install google-colab-cli`），执行一次 `gcloud auth application-default login`。

### 3. 给编程 agent 安装技能（可选）

```bash
# 默认安装到 ~/.agents/skills
ezgoogleone install-skills

# 或指定 agent：--claude、--codex、--gemini（Antigravity 也用它）、--opencode，或自己的目录
ezgoogleone install-skills --claude --codex
ezgoogleone install-skills --target /path/to/your/skills --copy
```

## 用法

### `gemini-web`（`gemini.google.com/app`）

```bash
# 检查登录状态和页面结构，不消耗额度
gemini-web check
gemini-web verify-lock --model neon --thinking high --deep-research

# 对话。--model 可以写简称，也可以写模型菜单里的原文，如 "2.5 Pro"
gemini-web chat --model neon --thinking high --prompt-file prompt.md --out reply.md

# Deep Research，通常要 4 到 10 分钟
gemini-web deep-research start --model neon --thinking high --prompt-file topic.md
# 过一会儿再保存报告。--space-id 是 start 输出的 "spaceId"
gemini-web deep-research check --space-id 42 --out report.md

# 关闭空闲的浏览器空间
gemini-web close
```

### `aistudio`（`aistudio.google.com`）

```bash
# 检查登录状态和页面结构，刷新模型列表
aistudio check
aistudio models --refresh

# 运行一条提示词，带文件、YouTube 链接、工具和 JSON Schema
aistudio run --model gemini-4-neon --thinking high --prompt-file prompt.md \
  --attach repo.zip spec.pdf --youtube https://youtu.be/dQw4w9WgXcQ \
  --tools search,code --schema schema.json --out answer.md

# 在同一个对话里继续问，或重新读取某一轮
aistudio send --chat https://aistudio.google.com/prompts/<id> --prompt "精简第二节" --out answer2.md
aistudio get --chat <id> --turn last --out answer.md

# 图片、语音、Build .zip 导出
aistudio image --model gemini-nano-banana-2.1 --prompt "等轴测技术架构图" --size 2K --aspect 16:9 --out-dir imgs/
aistudio speech --text "测试语音合成。" --voice Kira --out voice.wav
aistudio build-export --app https://aistudio.google.com/apps/<id> --out-dir exported-app/

# 查看本机记录的各模型用量，关闭空闲的浏览器空间
aistudio usage --days 7
aistudio close
```

要同时跑几个，就给每个一个不同的 `--space <name>`。下载仍然一个接一个进行。

### `gemini-api`（REST & Decisions API）

```bash
# 带联网搜索、文本文件和图片的提示词
gemini-api -m neon --thinking high --search --context notes.md --image chart.png -p "核查这些数据" -o review.md

# 用 gemini-decision-1 做判断：是或否、从几个标签里选、打分
gemini-api --decision-noul "这个改动是否破坏现有 CLI 参数？" --context patch.diff
gemini-api --decision "bug=逻辑缺陷" "feat=新能力" "chore=维护" -p "修复并发锁竞态"
gemini-api --decision-score "差" "中" "优" -p "评估文档清晰度" --decision-cache cache.jsonl

# 并行跑多个任务
gemini-api --batch jobs.json --workers 4
```

### `colab-kit`（Google Colab GPU/TPU）

```bash
colab-kit doctor
colab-kit usage
colab-kit sessions

# 运行一个脚本，跑完或报错后自动释放实例
colab-kit run --gpu A100 --high-mem train.py

# 保持会话，用完后停掉
colab-kit new -s eval1 --gpu L4
colab-kit upload -s eval1 ./dataset.tar /content/dataset.tar
colab-kit exec -s eval1 -f eval.py
colab-kit download -s eval1 /content/metrics.json ./metrics.json
colab-kit stop -s eval1
```

## 输出和设置

- `aistudio` 和 `gemini-web` 在 `stdout` 输出一个 JSON 对象，进度写到 `stderr`。
- 退出码：`0` 成功，`1` 运行出错或正忙，`2` 选项无效，`3` Google 改了页面，`4` 额度或频率受限，`5` 被安全或引用检查拦下，`6` 到达最大输出长度被截断，`7` 需要你登录或在浏览器里操作。
- 锁、用量记录和模型列表存在 `~/.local/state/ezgoogleone/` 和 `~/.cache/ezgoogleone/`；如果设了 `$XDG_STATE_HOME` 和 `$XDG_CACHE_HOME`，就存在它们下面。
- 禁止访问的目录：把目录名写进 `GEMINI_API_DENY_DIRS` 或 `COLAB_KIT_DENY_DIRS`（逗号分隔，如 `private,secrets`）。`gemini-api` 会拒绝读取其中的文件，`colab-kit` 会拒绝带有这些文件路径的命令。

## 开发

```bash
bun test packages/aistudio/tests packages/gemini-web/tests
python3 -m unittest discover -s packages/gemini-api/tests -v
python3 -m unittest discover -s packages/colab/tests -v
python3 -m unittest discover -s tests -v
```

提交之前，运行 `git config core.hooksPath .githooks` 打开隐私和密钥检查，见 [PRIVACY.md](PRIVACY.md)。

## 协议

[Apache-2.0](LICENSE)
