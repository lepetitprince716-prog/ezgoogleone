# ezgoogleone

[中文文档](README.zh-CN.md)

Command-line tools for Gemini Web, Google AI Studio, the Gemini API and Google Colab, with skills for
coding agents. Unofficial; not affiliated with Google.

| Tool | Use it for | Needs |
| --- | --- | --- |
| `gemini-web` | Gemini Web chat, and Deep Research reports that take 4 to 10 minutes | Bun, ego lite signed in to Google |
| `aistudio` | AI Studio chat with long context, files, YouTube links and JSON Schema; images, speech, and Build `.zip` export. No API key | Bun, ego lite signed in to Google |
| `gemini-api` | Text and JSON from the Gemini API, Google Search grounding, yes/no, choice and score decisions, batches | Python, `GEMINI_API_KEY` |
| `colab-kit` | Scripts on Google Colab GPUs and TPUs (`A100`, `L4`, `T4`, `H100`) | Python, `google-colab-cli`, `gcloud` |

`gemini-web` and `aistudio` drive the website in your own signed-in browser and can break when Google
changes the page. They never read or type passwords. The browser is
[ego lite](https://lite.ego.app/), which includes the `ego-browser` command they use. `gemini-api` and
`colab-kit` use official APIs. Google's terms and rate limits apply to all four.

## Install

### 1. Clone and put `bin/` on `PATH`

```bash
git clone https://github.com/lepetitprince716-prog/ezgoogleone.git
cd ezgoogleone
export PATH="$PWD/bin:$PATH"
```

Or symlink individual binaries into `~/.local/bin/`:

```bash
mkdir -p ~/.local/bin
ln -sf "$PWD/bin/"{ezgoogleone,gemini-web,aistudio,gemini-api,colab-kit} ~/.local/bin/
```

### 2. Check prerequisites

```bash
ezgoogleone doctor
```

Install only what you need:
- For `gemini-web` and `aistudio`: [Bun](https://bun.sh) (`>= 1.1`) and [ego lite](https://lite.ego.app/). Sign in to your Google account in ego lite, and check that `command -v ego-browser` finds the command. `aistudio build-export` also needs `unzip`.
- For `gemini-api`: Python `>= 3.10` and `export GEMINI_API_KEY=...` (or `~/.config/gemini-api/api_key`). No pip packages.
- For `colab-kit`: Python `>= 3.10`, `google-colab-cli` (`uv tool install google-colab-cli`), and `gcloud auth application-default login`.

### 3. Install the skills for your coding agent (optional)

```bash
# Default (~/.agents/skills)
ezgoogleone install-skills

# Or choose the agent: --claude, --codex, --gemini (also Antigravity), --opencode, or a folder of your own
ezgoogleone install-skills --claude --codex
ezgoogleone install-skills --target /path/to/your/skills --copy
```

## Usage

### `gemini-web` (`gemini.google.com/app`)

```bash
# Check sign-in and page layout without spending quota
gemini-web check
gemini-web verify-lock --model neon --thinking high --deep-research

# Chat. --model takes a short name or the exact text in the model menu, such as "2.5 Pro"
gemini-web chat --model neon --thinking high --prompt-file prompt.md --out reply.md

# Deep Research, usually 4 to 10 minutes
gemini-web deep-research start --model neon --thinking high --prompt-file topic.md
# Later, save the report. --space-id is the "spaceId" that start printed
gemini-web deep-research check --space-id 42 --out report.md

# Close idle browser spaces
gemini-web close
```

### `aistudio` (`aistudio.google.com`)

```bash
# Check sign-in and page layout, and refresh the model list
aistudio check
aistudio models --refresh

# Run a prompt with files, a YouTube link, tools and a JSON schema
aistudio run --model gemini-4-neon --thinking high --prompt-file prompt.md \
  --attach repo.zip spec.pdf --youtube https://youtu.be/dQw4w9WgXcQ \
  --tools search,code --schema schema.json --out answer.md

# Follow up in the same chat, or read a saved turn again
aistudio send --chat https://aistudio.google.com/prompts/<id> --prompt "Tighten section 2" --out answer2.md
aistudio get --chat <id> --turn last --out answer.md

# Images, speech, and Build .zip export
aistudio image --model gemini-nano-banana-2.1 --prompt "Isometric technical diagram" --size 2K --aspect 16:9 --out-dir imgs/
aistudio speech --text "Hello from AI Studio." --voice Kira --out voice.wav
aistudio build-export --app https://aistudio.google.com/apps/<id> --out-dir exported-app/

# Show recorded usage per model, and close idle browser spaces
aistudio usage --days 7
aistudio close
```

To run several at once, give each its own `--space <name>`. Downloads still run one after another.

### `gemini-api` (REST & Decisions API)

```bash
# Prompt with Google Search, a text file and an image
gemini-api -m neon --thinking high --search --context notes.md --image chart.png -p "Audit these numbers" -o review.md

# Decisions from gemini-decision-1: yes or no, one of several labels, or a score
gemini-api --decision-noul "Does this patch change any public CLI flag?" --context patch.diff
gemini-api --decision "bug=defect" "feat=new feature" "chore=maintenance" -p "Fix lock race"
gemini-api --decision-score "low" "medium" "high" -p "Rate clarity" --decision-cache cache.jsonl

# Several jobs in parallel
gemini-api --batch jobs.json --workers 4
```

### `colab-kit` (Google Colab GPU/TPU)

```bash
colab-kit doctor
colab-kit usage
colab-kit sessions

# Run one script. The runtime is released when it ends or fails
colab-kit run --gpu A100 --high-mem train.py

# Keep a session open, and stop it when you are done
colab-kit new -s eval1 --gpu L4
colab-kit upload -s eval1 ./dataset.tar /content/dataset.tar
colab-kit exec -s eval1 -f eval.py
colab-kit download -s eval1 /content/metrics.json ./metrics.json
colab-kit stop -s eval1
```

## Output and settings

- `aistudio` and `gemini-web` print one JSON object on `stdout`. Progress goes to `stderr`.
- Exit codes: `0` ok, `1` runtime error or busy, `2` invalid option, `3` Google changed the page, `4` quota or rate limit, `5` blocked by safety or recitation, `6` cut off at the maximum output length, `7` you need to sign in or act in the browser.
- Locks, usage records and model lists are kept in `~/.local/state/ezgoogleone/` and `~/.cache/ezgoogleone/`, or under `$XDG_STATE_HOME` and `$XDG_CACHE_HOME` if you set them.
- Off-limits folders: list folder names in `GEMINI_API_DENY_DIRS` or `COLAB_KIT_DENY_DIRS` (comma-separated, for example `private,secrets`). `gemini-api` then refuses to read files in them, and `colab-kit` refuses commands that name files in them.

## Development

```bash
bun test packages/aistudio/tests packages/gemini-web/tests
python3 -m unittest discover -s packages/gemini-api/tests -v
python3 -m unittest discover -s packages/colab/tests -v
python3 -m unittest discover -s tests -v
```

Before you commit, turn on the privacy and secret checks with `git config core.hooksPath .githooks`. See [PRIVACY.md](PRIVACY.md).

## License

[Apache-2.0](LICENSE)
