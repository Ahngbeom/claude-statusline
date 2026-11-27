# claude-statusline

[![GitHub Release](https://img.shields.io/github/v/release/ahngbeom/claude-statusline)](https://github.com/Ahngbeom/claude-statusline/releases)
[![CI](https://github.com/ahngbeom/claude-statusline/actions/workflows/ci.yml/badge.svg)](https://github.com/ahngbeom/claude-statusline/actions/workflows/ci.yml)

A detailed, informative statusline for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI.

Claude Code CLI를 위한 상세한 상태 표시줄입니다.

---

## Features / 기능

Display comprehensive session information in your Claude Code terminal:

Claude Code 터미널에 다양한 세션 정보를 표시합니다:

| Line | Content / 내용 |
|------|----------------|
| 1 | 📂 Directory (shortened when long) + Git branch (uncommitted files, commits to push/pull, optional breakdown) + PR/MR `!289 ✔` (clickable) │ Model (effort, thinking, fast), CLI version, Output style, ⌘ Session launch flags │ 💻 Memory |
| 2 | 🧠 Context usage (bar, + last prompt's change) │ Session time + tokens + cost (+ last prompt's cost) │ 🗄 Cache + Speed |
| 3 | 💰 Today │ Week │ Month usage & costs |

On narrow terminals (e.g. a portrait tablet/mobile-style split pane), the layout above automatically
shrinks — see "Compact Mode" under Customization below.

좁은 터미널(태블릿/모바일처럼 세로로 긴 분할 화면)에서는 위 레이아웃이 자동으로 축약됩니다 —
아래 "Customization" 섹션의 "축약 모드" 참고.

### Example Output / 예시 출력

```
📂 ~/projects/myapp  main (3 uncommitted, ↑2 to push) │ Opus 4.6 (high, thinking)  v1.0.44  explanatory  ⌘ -c plan │ 💻 Mem 42%
🧠 Context 45.2K/200K [============--------] 77% +4.2K │ Session 1.2M $0.12 +$0.03  3h 42m [====------] │ 🗄 87%  12.5K/m
💰 Today 2.1M  $4.32 │ Week 15.8M  $31.20 │ Month 48.2M  $95.50
```

- `3 uncommitted`: files with changes not yet committed (modified, staged, or untracked).
- `↑2 to push` / `↓1 to pull`: commits your branch is ahead of / behind its upstream.
- `detached a1b2c3d` replaces the branch name when HEAD is not on a branch.
- Each part is omitted when there's nothing to report. `STATUSLINE_SHOW_GIT_DETAIL=1` splits `uncommitted` into staged/modified/... (see "Git Detail & PR/MR"). Compact mode uses the short forms `main* ↑2↓1`.

- `3 uncommitted`: 아직 커밋하지 않은 변경 파일 수 (수정, 스테이징, 추적 안 된 파일 포함).
- `↑2 to push` / `↓1 to pull`: upstream보다 앞선(push할) / 뒤처진(pull할) 커밋 수.
- HEAD가 브랜치 위에 있지 않으면 브랜치명 대신 `detached a1b2c3d`로 표시됩니다.
- 보고할 내용이 없으면 각 부분은 생략됩니다. `STATUSLINE_SHOW_GIT_DETAIL=1`이면 `uncommitted`를 staged/modified 등으로 나눠 보여 줍니다("Git 상세·PR/MR" 참고). 축약 모드에서는 `main* ↑2↓1` 형태의 짧은 표기를 씁니다.

`+4.2K` / `+$0.03` are how much context and cost your last prompt added, counting every step Claude took to answer it — see "Last-prompt change" below.

`+4.2K` / `+$0.03`은 직전 질문 하나가 늘린 컨텍스트와 비용입니다. Claude가 답하느라 거친 모든 단계를 합친 값입니다 — 아래 "직전 질문 변화량" 참고.

`⌘ -c plan` means this session was started with `claude -c --permission-mode plan` — see "Session Launch Flags" below. The whole segment is omitted when the session was started with plain `claude`.

`⌘ -c plan`은 이 세션이 `claude -c --permission-mode plan`으로 시작되었음을 의미합니다 — 아래 "세션 기동 옵션" 참고. 플래그 없이 그냥 `claude`로 시작한 경우 세그먼트 전체가 생략됩니다.

With `STATUSLINE_UNICODE=1` / Unicode 모드:
```
📂 ~/projects/myapp  main │ Opus 4.6  v1.0.44  explanatory  │ 💻 Mem 42%
🧠 Context 45.2K/200K ▰▰▰▰▰▰▰▰▰▰▰▰▱▱▱▱▱▱▱▱ 77% │ Session 1.2M $0.12  3h 42m ▰▰▰▰▱▱▱▱▱▱ │ 🗄 87%  12.5K/m
💰 Today 2.1M  $4.32 │ Week 15.8M  $31.20 │ Month 48.2M  $95.50
```

Graceful degradation (without ccusage / ccusage 없이):
```
📂 ~/projects/myapp  main │ Opus 4.6  v1.0.44  explanatory  │ 💻 Mem 42%
🧠 Context 45.2K/200K [============--------] 77%
```

---

## Installation / 설치

### One-liner Install / 한 줄 설치

```bash
curl -fsSL https://raw.githubusercontent.com/ahngbeom/claude-statusline/main/install.sh | bash
```

### Manual Install / 수동 설치

1. Download statusline.sh and configure.sh / statusline.sh와 configure.sh 다운로드:
```bash
curl -fsSL https://raw.githubusercontent.com/ahngbeom/claude-statusline/main/statusline.sh \
  -o ~/.claude/statusline.sh
curl -fsSL https://raw.githubusercontent.com/ahngbeom/claude-statusline/main/configure.sh \
  -o ~/.claude/configure.sh
chmod +x ~/.claude/statusline.sh ~/.claude/configure.sh
```

2. Update settings / 설정 업데이트:

Edit `~/.claude/settings.json`:
```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

3. Restart Claude Code / Claude Code 재시작

### npm Install (GitHub Packages)

> **Note:** GitHub Packages requires authentication.
> You need a GitHub [Personal Access Token](https://github.com/settings/tokens) with `read:packages` scope.

1. Configure npm:
   ```bash
   echo "@ahngbeom:registry=https://npm.pkg.github.com" >> ~/.npmrc
   echo "//npm.pkg.github.com/:_authToken=YOUR_TOKEN" >> ~/.npmrc
   ```

2. Install:
   ```bash
   npm install -g @ahngbeom/claude-statusline
   ```

---

## Uninstall / 제거

```bash
curl -fsSL https://raw.githubusercontent.com/ahngbeom/claude-statusline/main/uninstall.sh | bash
```

Or if installed via npm / npm으로 설치한 경우:
```bash
npm uninstall -g @ahngbeom/claude-statusline
```

---

## Requirements / 요구사항

### Required / 필수

- **jq**: JSON parsing / JSON 파싱
  ```bash
  # macOS
  brew install jq

  # Ubuntu/Debian
  sudo apt install jq

  # Fedora
  sudo dnf install jq
  ```

### Recommended / 권장

- **ccusage**: For usage statistics (tokens, costs, session info)
  ```bash
  npm install -g ccusage
  ```
  Or use via npx (automatic) / 또는 npx로 자동 실행

### Optional / 선택

- **gdate**: macOS date compatibility / macOS 날짜 호환
  ```bash
  brew install coreutils
  ```

---

## Color Indicators / 색상 표시

These are the defaults. Both the colors and the percentage cutoffs below are customizable — see
[Color Customization](#color-customization--색상-커스터마이징) and
[Threshold Customization](#threshold-customization--임계값-커스터마이징) under Customization.

아래는 기본값입니다. 색상과 퍼센트 기준값 모두 커스터마이징 가능합니다 — Customization 섹션의
[색상 커스터마이징](#color-customization--색상-커스터마이징), [임계값 커스터마이징](#threshold-customization--임계값-커스터마이징) 참고.

### Context Window / 컨텍스트 윈도우

| Remaining / 남은 용량 | Color / 색상 |
|----------------------|--------------|
| > 40% | 🟢 Mint Green |
| 20-40% | 🟠 Peach |
| < 20% | 🔴 Coral Red |

### Session Time / 세션 시간

| Remaining / 남은 시간 | Color / 색상 |
|----------------------|--------------|
| > 25% | 🟢 Light Green |
| 10-25% | 🟡 Light Yellow |
| < 10% | 🔴 Light Pink |

### Memory Usage / 메모리 사용량

| Usage / 사용량 | Color / 색상 |
|---------------|--------------|
| < 60% | 🟢 Green |
| 60-79% | 🟡 Yellow |
| ≥ 80% | 🔴 Red |

---

## Usage Counters / 사용량 카운터

Line 3의 `Today` / `Week` / `Month` 값은 **[ccusage](https://github.com/ryoppippi/ccusage)** 가 보고하는 **달력 기준** 누적치입니다:

- `Today`: 오늘 자정(로컬 TZ)부터의 사용량
- `Week`: 이번 ISO 달력 주(월요일 시작) 누적
- `Month`: 이번 달력 월 누적

> ⚠️ **Anthropic의 weekly rate limit은 rolling 7-day window** 기반입니다 (2026-05-06 정책 변경 이후에도 유지). 즉 Line 3의 `Week` 표시는 **정책 한도 게이지가 아니라 달력 주간 회고용**입니다. 한도 잔량은 Claude Code 내장 `/status` 명령으로 확인하세요.
>
> Anthropic's weekly rate limit uses a **rolling 7-day window**. The `Week` counter on Line 3 reflects **calendar-week** spend (via ccusage), not progress toward the weekly limit. Use `/status` inside Claude Code for the official limit gauge.

Line 2의 `Session` 시간/토큰은 ccusage가 추적하는 **5시간 rolling window** (active block) 기준입니다. 2026-05-06 정책 변경으로 5시간 한도가 2배로 증가했지만 윈도우 길이(5h) 자체는 동일합니다.

---

## Configuration Interface / 설정 인터페이스

`configure.sh` (installed next to `statusline.sh` in `~/.claude/`) lets each user persist their own
display preferences to `~/.claude/statusline.conf`, instead of exporting environment variables in a
shell profile. An environment variable that's already set always takes priority over the config file.

`configure.sh`(`statusline.sh`와 같은 `~/.claude/`에 설치됨)로 각 사용자가 자신의 표시 설정을
셸 프로필에 환경변수를 export하는 대신 `~/.claude/statusline.conf`에 영구 저장할 수 있습니다.
이미 설정된 환경변수는 항상 설정 파일보다 우선합니다.

Running `configure.sh` with no arguments on a real terminal opens a full arrow-key TUI: a single
scrollable list of every setting (grouped by category) with a "Live Preview" panel — `statusline.sh`
rendered with your current settings — pinned at the top of the screen the whole time, updated immediately
after every change instead of scrolling away.

`configure.sh`를 인자 없이 실행하면 실제 터미널에서는 화살표 키로 조작하는 풀 TUI가 열립니다: 카테고리별로
묶인 전체 설정을 하나의 스크롤 목록으로 보여주고, 화면 상단에 "Live Preview" 패널(현재 설정 그대로
렌더링된 `statusline.sh` 결과)이 항상 고정되어 값을 바꿀 때마다 그 자리에서 즉시 갱신됩니다.

| Key / 키 | Action / 동작 |
|----------|----------------|
| `↑` `↓` | Move the cursor / 커서 이동 |
| `PgUp` `PgDn` | Move a page at a time / 페이지 단위 이동 |
| `Enter` / `Space` | Toggle an on/off field, or open exact-value entry for others / on-off 필드는 즉시 전환, 나머지는 정확한 값 입력창 |
| `←` `→` | Nudge a color/percent value by ±1 / 색상·퍼센트 값을 ±1씩 조정 |
| `r` | Reset the current field to its default / 현재 항목을 기본값으로 리셋 |
| `R` | Reset everything (with confirmation) / 전체 리셋(확인 후) |
| `q` / `Esc` | Quit / 종료 |

Piped/non-interactive input (scripts, CI) and `configure.sh menu` explicitly both fall back to a simpler
numbered menu instead — same "Live Preview" panel, but redrawn after each screen rather than pinned.

파이프/비대화형 입력(스크립트, CI)이나 `configure.sh menu`를 명시적으로 실행하면 더 단순한 번호 메뉴로
대신 동작합니다 — 같은 "Live Preview" 패널을 보여주지만 화면마다 다시 그려지는 방식이며 고정되지는
않습니다.

```bash
~/.claude/configure.sh              # full arrow-key TUI on a real terminal (numbered menu otherwise)
~/.claude/configure.sh menu         # force the numbered menu even on a real terminal
~/.claude/configure.sh list         # show every setting: effective value + source (env/config/default)
~/.claude/configure.sh set STATUSLINE_SHOW_WEEK 0
~/.claude/configure.sh get STATUSLINE_SHOW_WEEK
~/.claude/configure.sh unset STATUSLINE_SHOW_WEEK   # revert to default
~/.claude/configure.sh reset -y                     # remove the whole config file
~/.claude/configure.sh preview                      # render statusline.sh with current settings
```

## Customization / 커스터마이징

Use `configure.sh` above, or edit `~/.claude/statusline.sh` directly for anything not exposed there:

위 `configure.sh`를 사용하거나, 거기서 다루지 않는 항목은 `~/.claude/statusline.sh`를 직접 편집하세요:

### Environment Variables / 환경 변수

| Variable | Effect |
|----------|--------|
| `NO_COLOR=1` | Disable ANSI colors / 색상 비활성화 |
| `STATUSLINE_UNICODE=1` | Use `▰▱` block chars instead of `=-` (may misalign in some terminals) |
| `STATUSLINE_MAX_CONTEXT=<tokens>` | Override the context window size used by the JSONL fallback (older Claude Code without the `context_window` stdin field), e.g. for a new model not yet recognized by `get_max_context()` / `context_window` stdin 필드가 없는 구버전에서 fallback 컨텍스트 크기를 오버라이드 (신규 모델 즉시 대응용) |
| `STATUSLINE_HIDE_COST=1` | Hide session cost (Line 2) and all of Line 3 (Today/Week/Month) — for orgs that don't want cost exposed in the terminal / Line 2의 세션 비용과 Line 3 전체(Today/Week/Month)를 숨김 (비용 노출을 꺼리는 조직용) |
| `STATUSLINE_COMPACT=1` / `=0` | Force the compact layout on or off, overriding `$COLUMNS` auto-detection / 터미널 폭과 무관하게 축약 레이아웃을 강제 on/off |
| `STATUSLINE_COMPACT_WIDTH=<cols>` | Auto-compact trigger threshold, default `80` — compact mode kicks in when `$COLUMNS` is below this / 자동 축약 전환 기준 폭 (기본값 80) |
| `STATUSLINE_CONFIG_FILE=<path>` | Override the `~/.claude/statusline.conf` path read/written by `configure.sh` / `configure.sh`가 읽고 쓰는 설정 파일 경로 오버라이드 |
| `STATUSLINE_SESSION_CMD=<cmd>` | Override the auto-detected launch command, e.g. `claude -c` — see "Session Launch Flags" below / 자동 감지된 기동 명령어를 직접 지정 (아래 "세션 기동 옵션" 참고) |
| `STATUSLINE_PATH_MAX=<chars>` | Shorten the Line 1 directory beyond this length, default `32`; `0` never shortens — see "Long Paths" below / Line 1 디렉터리를 이 길이 넘으면 축약 (기본값 32, `0`이면 축약 안 함) |
| `STATUSLINE_PATH_LINK=1` | Make the Line 1 directory Cmd/Ctrl+clickable to open it in Finder/Explorer / Line 1 디렉터리를 클릭해서 Finder/탐색기로 열기 |

### Per-line Display Toggles / 라인별 표시 토글

All default to `1` (shown); set to `0` to hide. `STATUSLINE_SHOW_GIT=0`/`STATUSLINE_SHOW_MEM=0`/`STATUSLINE_SHOW_SESSION_CMD=0` also skip the underlying git/memory/process-lookup subprocess call, not just the rendering.

전부 기본값 `1`(표시)이며, `0`으로 설정하면 숨겨집니다. `STATUSLINE_SHOW_GIT=0`/`STATUSLINE_SHOW_MEM=0`/`STATUSLINE_SHOW_SESSION_CMD=0`은 렌더링뿐 아니라 해당 git/메모리/프로세스 조회 서브프로세스 호출 자체도 건너뜁니다.

| Variable | Hides |
|----------|-------|
| `STATUSLINE_SHOW_GIT=0` | Line 1 git branch segment entirely / Line 1 git 브랜치 세그먼트 전체 |
| `STATUSLINE_SHOW_GIT_STATUS=0` | Only the `(3 uncommitted, ↑2 to push)` part (branch name stays) / 괄호 안 개수만 (브랜치명은 유지) |
| `STATUSLINE_SHOW_PR=0` | Line 1 PR/MR number and pipeline mark / Line 1 PR/MR 번호와 파이프라인 표시 |
| `STATUSLINE_HYPERLINKS=0` | Only the links on the PR/MR number, pipeline mark and directory (text stays) / PR/MR·파이프라인·디렉터리 링크만 (글자는 유지) |
| `STATUSLINE_SHOW_CC_VERSION=0` | Line 1 CLI version (`v1.0.44`) |
| `STATUSLINE_SHOW_OUTPUT_STYLE=0` | Line 1 output style |
| `STATUSLINE_SHOW_EFFORT=0` | Line 1 `(high, thinking, fast)` after the model / 모델명 뒤 effort·thinking·fast |
| `STATUSLINE_SHOW_MEM=0` | Line 1 `💻 Mem NN%` |
| `STATUSLINE_SHOW_SESSION_CMD=0` | Line 1 `⌘ ...` session launch flags / Line 1 세션 기동 옵션 |
| `STATUSLINE_SHOW_SESSION=0` | Line 2 Session segment (tokens/cost/time/bar) |
| `STATUSLINE_SHOW_CACHE=0` | Line 2 `🗄 NN%` cache hit rate |
| `STATUSLINE_SHOW_SPEED=0` | Line 2 tokens/min |
| `STATUSLINE_SHOW_DELTA=0` | Line 2 last-prompt change (`+4.2K`, `+$0.03`); also stops writing `~/.claude/statusline-state/` / 직전 질문 변화량 (상태 파일 쓰기도 중단) |
| `STATUSLINE_SHOW_TODAY=0` | Line 3 Today |
| `STATUSLINE_SHOW_WEEK=0` | Line 3 Week |
| `STATUSLINE_SHOW_MONTH=0` | Line 3 Month |

`STATUSLINE_SHOW_GIT_DETAIL` and `STATUSLINE_SHOW_TURN_EFFORT` are opt-in (default `0`) — see "Git Detail & PR/MR" and "Model Effort" below.

`STATUSLINE_SHOW_GIT_DETAIL`과 `STATUSLINE_SHOW_TURN_EFFORT`는 기본값이 `0`(꺼짐)인 opt-in 토글입니다 — 아래 "Git 상세·PR/MR", "모델 effort 표시" 참고.

### Themes / 테마

`STATUSLINE_THEME` picks a preset of colors, icons and separator in one setting. A theme only fills in
keys you have not set yourself, so any individual `STATUSLINE_COLOR_*` / `STATUSLINE_ICON_*` /
`STATUSLINE_SEP_CHAR` (env var or config file) still wins. An unknown name changes nothing. The git
segment keeps its words in every theme.

`STATUSLINE_THEME`으로 색·아이콘·구분자 묶음을 한 번에 고릅니다. 테마는 직접 설정하지 않은 키만 채우므로,
개별 `STATUSLINE_COLOR_*` / `STATUSLINE_ICON_*` / `STATUSLINE_SEP_CHAR`(환경 변수든 설정 파일이든)가 항상
우선합니다. 없는 이름이면 아무것도 바뀌지 않습니다. git 세그먼트는 어느 테마에서나 단어로 표시합니다.

```bash
~/.claude/configure.sh set STATUSLINE_THEME space
```

| Theme | Line 1 / Line 2 |
|-------|-----------------|
| `default` | `📂 ~/w/myapp  main  │ Opus 4.6 …` / `🧠 Context 45.0K/200.0K …` |
| `space` | `✧ ~/w/myapp  main  ⋆ Opus 4.6 …` / `☾ Context 45.0K/200.0K …` |
| `tempo-ember` `tempo-thread` | `📂 ~/w/myapp  main  │ Opus 4.6 …` (colors only) |

`space` is a constellation theme: icons ✧ (dir) ☾ (context) ✶ (cost) ◌ (cache) ◍ (memory), separator ⋆,
and a violet/blue palette shared with the `space` theme of
[shell-prompt](https://github.com/Ahngbeom/shell-prompt), so the shell prompt and the statusline match.

`space`는 별자리 테마입니다. 아이콘 ✧(경로) ☾(컨텍스트) ✶(비용) ◌(캐시) ◍(메모리), 구분자 ⋆, 보라·남색 팔레트를
[shell-prompt](https://github.com/Ahngbeom/shell-prompt)의 `space` 테마와 함께 써서 셸 프롬프트와 statusline의
모양을 맞춥니다.

`tempo-ember` (warm umber) and `tempo-thread` (blue-black) change colors only, using the palette of
[tempo-theme](https://github.com/Ahngbeom/tempo-theme): the path in the frame color, git and healthy tiers in
green, warnings in yellow, critical in red-orange. They match the `tempo-*` themes of shell-prompt and look
right on a terminal set to the same tempo variant.

`tempo-ember`(먹)와 `tempo-thread`(시간선)는 [tempo-theme](https://github.com/Ahngbeom/tempo-theme)의 색만
바꿉니다. 경로는 틀 색, git과 정상 단계는 녹색, 경고는 노랑, 위험은 적주황입니다. shell-prompt의 `tempo-*`
테마와 같은 색이고, 터미널 색도 같은 tempo 변형으로 맞추면 바탕과 어울립니다.

### Color Customization / 색상 커스터마이징

Each rendered element's [xterm 256-color](https://www.ditig.com/256-colors-cheat-sheet) code can be
overridden individually. An out-of-range or non-numeric value silently falls back to the default (same
graceful-degradation contract as the rest of the script); `NO_COLOR=1` still disables all color output
regardless of these.

각 렌더링 요소의 [xterm 256색](https://www.ditig.com/256-colors-cheat-sheet) 코드를 개별적으로
오버라이드할 수 있습니다. 범위를 벗어나거나 숫자가 아닌 값은 조용히 기본값으로 폴백합니다(스크립트의
다른 부분과 동일한 graceful-degradation 원칙). `NO_COLOR=1`이 설정되면 이 값들과 무관하게 색상 출력
전체가 비활성화됩니다.

| Variable | Default | Element |
|----------|---------|---------|
| `STATUSLINE_COLOR_DIR` | 117 | Line 1 directory |
| `STATUSLINE_COLOR_MODEL` | 147 | Line 1 model name |
| `STATUSLINE_COLOR_GIT` | 150 | Line 1 git branch |
| `STATUSLINE_COLOR_CC_VERSION` | 249 | Line 1 CLI version |
| `STATUSLINE_COLOR_OUTPUT_STYLE` | 245 | Line 1 output style |
| `STATUSLINE_COLOR_SESSION_CMD` | 245 | Line 1 session launch flags |
| `STATUSLINE_COLOR_SEP` | 240 | Separator character (all lines) |
| `STATUSLINE_COLOR_CACHE` | 120 | Line 2 cache hit rate / tokens-per-min |
| `STATUSLINE_COLOR_TODAY` | 153 | Line 3 Today |
| `STATUSLINE_COLOR_WEEK` | 183 | Line 3 Week |
| `STATUSLINE_COLOR_MONTH` | 216 | Line 3 Month |
| `STATUSLINE_COLOR_CTX_OK` / `_WARN` / `_CRIT` | 158 / 215 / 203 | Context bar, 3-tier by remaining % (see `STATUSLINE_THRESHOLD_CTX_*` below) |
| `STATUSLINE_COLOR_SESSION_OK` / `_WARN` / `_CRIT` | 194 / 228 / 210 | Session segment, 3-tier by remaining % |
| `STATUSLINE_COLOR_MEM_OK` / `_WARN` / `_CRIT` | 120 / 220 / 196 | Line 1 Mem indicator, 3-tier by used % |
| `STATUSLINE_COLOR_PR_OK` / `_WARN` / `_CRIT` / `_DRAFT` | 114 / 221 / 203 / 245 | PR/MR number by review state (approved / pending / changes requested / draft) and pipeline mark (passed / running / failed / canceled) |

### Icon Customization / 아이콘 커스터마이징

| Variable | Default | Element |
|----------|---------|---------|
| `STATUSLINE_ICON_DIR` | 📂 | Line 1 directory prefix |
| `STATUSLINE_ICON_CONTEXT` | 🧠 | Line 2 context segment prefix |
| `STATUSLINE_ICON_COST` | 💰 | Line 3 (and compact Line 3) cost segment prefix |
| `STATUSLINE_ICON_CACHE` | 🗄 | Line 2 cache hit rate prefix |
| `STATUSLINE_ICON_MEM` | 💻 | Line 1 memory indicator prefix |
| `STATUSLINE_ICON_SESSION_CMD` | ⌘ | Line 1 session launch flags prefix |

### Session Launch Flags / 세션 기동 옵션

Line 1 shows which CLI flags the current session was started with, so you can tell a fresh session from
a `claude -c` one at a glance — and spot a window running with `--dangerously-skip-permissions`.

Line 1에 현재 세션이 어떤 CLI 플래그로 시작되었는지 표시되어, 새로 시작한 세션과 `claude -c`로 이어붙인
세션을 한눈에 구분할 수 있고 `--dangerously-skip-permissions`가 걸린 창도 바로 알아볼 수 있습니다.

```
⌘ -c plan effort:high        # claude -c --permission-mode plan --effort high
⌘ resume bypass              # claude --resume <id> --dangerously-skip-permissions
⌘ agent:reviewer +mcp        # claude --agent reviewer --mcp-config ./servers.json
(nothing)                    # claude
```

| argv | Rendered as |
|------|-------------|
| `-c` / `--continue` | `-c` |
| `-r` / `--resume` | `resume` (the session UUID is never shown) |
| `--fork-session` | `fork` |
| `--permission-mode <m>` | the mode name itself (`plan`, `acceptEdits`, ...) |
| `--dangerously-skip-permissions` | `bypass` |
| `--bare` / `--worktree` | `bare` / `wt` |
| `--effort` / `--agent` / `--teammate-mode` | `effort:<v>` / `agent:<v>` / `teammate:<v>` (`effort:<v>` drops out while the model shows the live level — see "Model Effort") |
| `--add-dir` | `+dir` |
| `--settings` / `--mcp-config` / `--agents` | `+settings` / `+mcp` / `+agents` (values never shown) |
| `--system-prompt[-file]`, `--append-system-prompt[-file]` | `+sysprompt` (value never shown) |
| `-d` / `--debug` / `--verbose` | `debug` |
| anything else (`--model`, `--session-id`, `--name`, the prompt itself) | not shown |

Values are only rendered when they match `[A-Za-z0-9._-]{1,20}`; anything else (a path, a prompt, an
ANSI escape) is dropped and just the flag name renders. Output is deduped and capped at 40 characters,
and the whole segment is omitted in compact mode.

값은 `[A-Za-z0-9._-]{1,20}` 패턴에 맞을 때만 렌더링되고, 그 외(경로·프롬프트·ANSI 이스케이프 등)는
버려지고 플래그 이름만 표시됩니다. 결과는 중복 제거 후 40자로 제한되며, 축약 모드에서는 세그먼트 전체가
생략됩니다.

**Where this comes from / 데이터 출처.** Claude Code does not pass any CLI argument (or the permission
mode) to statusline scripts via stdin — its documented payload has no such field. So this reads the argv
of the nearest ancestor `claude` process instead: zero subprocesses on Linux (`/proc/<pid>/cmdline`),
normally one `ps` call on macOS/BSD.

Claude Code는 CLI 인자(그리고 권한 모드)를 statusline 스크립트의 stdin으로 전달하지 않습니다 — 공식
스키마에 해당 필드가 없습니다. 따라서 가장 가까운 상위 `claude` 프로세스의 argv를 직접 읽습니다:
Linux는 서브프로세스 0개(`/proc/<pid>/cmdline`), macOS/BSD는 통상 `ps` 호출 1회입니다.

**Two caveats / 주의사항 2가지**

1. This is the **launch** argv, so `--permission-mode` here is the value the session *started* with.
   Changing the mode mid-session with Shift+Tab does not update it (argv is immutable, and the live
   value isn't available to statusline scripts at all).
2. If a wrapper, multiplexer or shell function sits more than 3 process levels between Claude Code and
   the statusline script, auto-detection finds nothing and the segment stays empty. Set
   `STATUSLINE_SESSION_CMD` (env var or `configure.sh set`) to the command string you want parsed —
   it goes through the exact same whitelist above.

1. 이 값은 **기동 시점** argv입니다. 따라서 `--permission-mode`는 세션이 *시작될 때*의 값이며, 세션 중
   Shift+Tab으로 모드를 바꿔도 갱신되지 않습니다 (argv는 불변이고, 실시간 값은 statusline 스크립트에
   전달되지 않습니다).
2. 래퍼·멀티플렉서·셸 함수가 Claude Code와 statusline 스크립트 사이에 3단계 넘게 끼어 있으면 자동 감지가
   실패해 세그먼트가 비어 있게 됩니다. 이 경우 `STATUSLINE_SESSION_CMD`(환경변수 또는 `configure.sh set`)에
   파싱할 명령어 문자열을 직접 지정하세요 — 위와 완전히 동일한 화이트리스트를 통과합니다.

### Model Effort / 모델 effort 표시

The model name carries the session's reasoning effort, plus `thinking` / `fast` while extended
thinking / fast mode are on (stdin `effort.level`, `thinking.enabled`, `fast_mode`). A mid-session
`/effort` change shows up on the next render. The compact layout keeps only the effort.

모델명 뒤에 세션의 reasoning effort와, extended thinking·fast 모드가 켜져 있으면 `thinking`/`fast`가
붙습니다(stdin `effort.level`, `thinking.enabled`, `fast_mode`). 세션 중 `/effort`로 바꾼 값도 다음
렌더링에 반영됩니다. 축약 레이아웃에는 effort만 남습니다.

```
Opus 5.5 (high, thinking, fast)
Opus 5.5 (xhigh)
Haiku 4.5 (thinking)         # model without effort support
Opus 5.5                     # nothing on, or STATUSLINE_SHOW_EFFORT=0
```

- While the live level is shown, the launch-time `effort:<v>` drops out of `⌘ ...` (`/effort` outranks `--effort`).
  실시간 레벨이 표시되는 동안 `⌘ ...`의 기동 시점 `effort:<v>`는 빠집니다.
- A subagent's effort is never shown — the statusline input reports the session level only.
  subagent의 effort는 표시되지 않습니다 — statusline 입력에는 세션 레벨만 옵니다.

**Turn effort (opt-in)** — `STATUSLINE_SHOW_TURN_EFFORT=1` adds `turn:<level>` when the most recent
response ran at a level other than the session's, as with `ultrathink` or a skill's `effort` frontmatter.
Full layout only.

**턴 effort (opt-in)** — `STATUSLINE_SHOW_TURN_EFFORT=1`이면 가장 최근 응답이 세션과 다른 레벨로
실행됐을 때(`ultrathink`, skill `effort` frontmatter) `turn:<level>`을 덧붙입니다. 전체 레이아웃 전용.

```
Opus 5.5 (high, turn:xhigh, thinking)    # ultrathink turn in a high-effort session
```

- It reads the last 50 lines of the session transcript on every render (one `tail`), using a field Claude
  Code does not document — if a Claude Code update drops it, `turn:` simply stops appearing.
  매 렌더링마다 transcript 마지막 50줄을 읽으며(`tail` 1회) Claude Code가 문서화하지 않은 필드를 씁니다 —
  업데이트로 필드가 사라지면 `turn:`이 조용히 안 보이게 될 뿐입니다.
- It describes the **last response**: it appears with the turn's first response and stays until the next
  turn's first response (submitting a prompt doesn't re-run the statusline). Right after `/effort`, it can
  show the previous turn's level until the next response.
  **마지막 응답** 기준입니다: 그 턴의 첫 응답부터 다음 턴의 첫 응답까지 보입니다(질문 제출은 statusline을
  다시 그리지 않음). `/effort` 직후에는 다음 응답 전까지 이전 턴의 레벨이 보일 수 있습니다.
- It cannot tell `ultrathink` from a skill.
  `ultrathink`인지 skill인지는 구분하지 않습니다.

### Git Detail & PR/MR / Git 상세·PR/MR

**Git detail** — `STATUSLINE_SHOW_GIT_DETAIL=1` splits `N uncommitted` into what kind of change each
file has (full layout only; compact mode keeps `*`). The most urgent state comes first:

`STATUSLINE_SHOW_GIT_DETAIL=1`이면 `N uncommitted`를 변경 종류별로 나눠 보여 줍니다(전체 레이아웃만,
축약 모드는 `*` 유지). 가장 급한 상태가 앞에 옵니다:

```
main (rebasing, 1 conflicted, 2 staged, 1 modified, 3 untracked, 1 stashed, ↑1 to push, ↓2 to pull)
```

| Word | Meaning / 의미 |
|------|----------------|
| `rebasing` `merging` `cherry-picking` `reverting` `bisecting` | operation in progress / 진행 중인 작업 |
| `N conflicted` `N staged` `N modified` `N untracked` | entries counted the way `git status` lists them: a new untracked directory is one entry, and `status.showUntrackedFiles` is honored / `git status`가 보여 주는 항목 기준 (새 untracked 디렉터리는 1개, `status.showUntrackedFiles` 설정을 따름). A file both staged and modified counts in both / 스테이징 후 다시 수정한 파일은 양쪽에 셈 |
| `N stashed` | stash entries / stash 개수 |
| `↑N to push` `↓N to pull` | commits ahead / behind upstream / upstream 대비 앞선·뒤처진 커밋 |

**PR/MR** — when the current branch has an open pull request (GitHub) or merge request (GitLab,
including self-managed), Line 1 shows its number right after the branch: `#12` / `!289`. The data is the
`pr` object Claude Code itself passes to the statusline (the same lookup as its footer badge), so it needs
what that badge needs: `gh auth login` for GitHub, and Claude Code v2.1.234+ with `glab auth login` for
GitLab. The color follows the review state (`STATUSLINE_COLOR_PR_*`), and `draft` is spelled out.

현재 브랜치에 열린 PR(GitHub)이나 MR(GitLab, self-managed 포함)이 있으면 브랜치 뒤에 번호가
표시됩니다(`#12` / `!289`). 데이터는 Claude Code가 statusline에 넘겨 주는 `pr` 객체(하단 배지와 같은 조회
결과)라서, GitHub는 `gh auth login`, GitLab은 Claude Code v2.1.234 이상 + `glab auth login`이 필요합니다.
색상은 리뷰 상태를 따릅니다.

**Clickable links** — the number (and the pipeline mark) are [OSC 8](https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda)
hyperlinks: Cmd+click (macOS) / Ctrl+click opens them in the browser. Works in iTerm2, WezTerm, Kitty,
VS Code's terminal; Terminal.app shows plain text. Inside tmux add
`set -as terminal-features ",*:hyperlinks"` to `~/.tmux.conf`. `STATUSLINE_HYPERLINKS=0` turns links off.

번호와 파이프라인 표시는 OSC 8 링크라 Cmd+클릭(macOS)/Ctrl+클릭으로 브라우저에서 열립니다. iTerm2,
WezTerm, Kitty, VS Code 터미널에서 동작하고 Terminal.app은 글자만 보입니다. tmux 안에서는
`~/.tmux.conf`에 위 설정을 추가하세요.

**Pipeline mark via `git-mr`** — Claude Code's `pr` object has no CI state. If `git-mr` (shipped in
`bin/`) is on `PATH`, the segment also shows the pipeline: `✔` passed, `✘` failed, `●` running, `⊘`
canceled, linked to the pipeline page. `git-mr` needs `jq` plus a logged-in `glab` (GitLab) or `gh`
(GitHub). The statusline only reads its cache; a stale entry (default 120 s, `GIT_MR_TTL`) is refreshed in
the background, so a render never waits on the network.

Claude Code의 `pr`에는 CI 상태가 없습니다. `git-mr`이 PATH에 있으면 파이프라인 표시(✔ 성공, ✘ 실패,
● 실행 중, ⊘ 취소)가 붙고 파이프라인 페이지로 링크됩니다. statusline은 캐시만 읽고, 오래된 캐시(기본
120초)는 백그라운드에서 갱신하므로 렌더가 네트워크를 기다리지 않습니다.

- npm install puts `git-mr` on `PATH` automatically. / npm 설치 시 자동으로 PATH에 등록됩니다.
- Otherwise / 그 외:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/ahngbeom/claude-statusline/main/bin/git-mr -o ~/.local/bin/git-mr
  chmod +x ~/.local/bin/git-mr
  ```
- Fork workflows work too: the MR/PR is looked up in the upstream project/repo first. / fork에서 올린 MR/PR은 원본 프로젝트에서 먼저 찾습니다.
- It is also a git subcommand / git 서브커맨드로도 쓸 수 있습니다: `git mr` (summary + link), `git mr --open`,
  `git mr --url`, `git mr --help`.

**Shell prompt** — `shell/git-prompt.sh` adds the branch status and the same PR/MR segment to a bash or
zsh prompt, using git's own `__git_ps1`. Source it from `~/.bashrc` / `~/.zshrc`
(`GIT_PROMPT_MR=0` hides the PR/MR part):

`shell/git-prompt.sh`를 `~/.bashrc`/`~/.zshrc`에서 source하면 셸 프롬프트에도 브랜치 상태와 같은
PR/MR 표시가 나옵니다:

```bash
[ -f ~/.config/shell/git-prompt.sh ] && . ~/.config/shell/git-prompt.sh
```
```
dev@host:~/repo (main *+%=) !289 ✔$
```

### Threshold Customization / 임계값 커스터마이징

The percentage cutoffs that pick which 3-tier color renders — see the "Color Indicators" section above
for what each tier means.

어느 3단계 색상을 쓸지 결정하는 퍼센트 기준값입니다 — 각 단계의 의미는 위 "Color Indicators" 섹션
참고.

| Variable | Default | Meaning |
|----------|---------|---------|
| `STATUSLINE_THRESHOLD_CTX_WARN` / `_CRIT` | 40 / 20 | Context remaining % at/below which the bar turns warn/crit-colored |
| `STATUSLINE_THRESHOLD_MEM_WARN` / `_CRIT` | 60 / 80 | Memory used % at/above which Mem turns warn/crit-colored |
| `STATUSLINE_THRESHOLD_SESSION_WARN` / `_CRIT` | 25 / 10 | Session remaining % at/below which Session turns warn/crit-colored |

### Separator Character / 구분자 문자

| Variable | Default | Effect |
|----------|---------|--------|
| `STATUSLINE_SEP_CHAR` | `│` | Replaces the separator character between segments on every line / 모든 라인의 세그먼트 구분자 문자 교체 |

### Long Paths / 긴 경로

When the directory is longer than `STATUSLINE_PATH_MAX` (default 32), folder names are shortened
from the left, one at a time, until it fits. The folder you're in and the project folder
(`workspace.project_dir`) always stay whole. If that's still too long, everything before the project
folder becomes `…`, and as a last resort only the end of the path is shown.

디렉터리가 `STATUSLINE_PATH_MAX`(기본값 32)보다 길면 왼쪽 폴더명부터 하나씩 첫 글자로 줄여 길이에
맞춥니다. 현재 폴더와 프로젝트 폴더(`workspace.project_dir`)는 항상 그대로 둡니다. 그래도 길면
프로젝트 폴더 앞부분을 `…`로 바꾸고, 최후에는 경로 끝부분만 보여줍니다.

```
~/personal/claude-statusline              fits, unchanged / 그대로
~/w/m/mobidoc-server/s/m/j/u/api          shortened, project kept / 축약, 프로젝트명 유지
…/mobidoc-server/s/m/j/u/api              prefix dropped / 앞부분 생략
```

**Open in Finder/Explorer:** with `STATUSLINE_PATH_LINK=1`, the directory becomes an
[OSC 8](https://code.claude.com/docs/en/statusline) `file://` link to the full path. Cmd+click
(macOS) or Ctrl+click (Windows/Linux) opens the folder with your system's default app; hovering shows
the full path. Requires a terminal with hyperlink support (iTerm2, Kitty, WezTerm, ...). tmux and SSH
may strip the link — the text still shows, it just isn't clickable. Off by default.

**Finder/탐색기로 열기:** `STATUSLINE_PATH_LINK=1`이면 디렉터리가 전체 경로를 가리키는 `file://`
링크가 됩니다. Cmd+클릭(macOS) 또는 Ctrl+클릭(Windows/Linux)하면 시스템 기본 앱으로 폴더가 열리고,
마우스를 올리면 전체 경로가 보입니다. 하이퍼링크를 지원하는 터미널(iTerm2, Kitty, WezTerm 등)이
필요하며, tmux/SSH에서는 링크가 제거될 수 있습니다(글자는 그대로 보이고 클릭만 안 됨). 기본값은 꺼짐.

### Last-prompt change / 직전 질문 변화량

After `%` on the Context bar and after the Session cost, a dim `+4.2K` / `+$0.03` shows how much your
last prompt added. One prompt usually takes several steps (reading files, running commands); the
change covers all of them and grows while Claude is still working. It stays until your next prompt
changes it, and is negative (`-120.0K`) after `/compact`. Requires Claude Code's `prompt_id` stdin
field; without it, the change covers only the latest step. Hidden in compact mode.

Context 바의 `%` 뒤와 Session 비용 뒤에 흐린 색으로 `+4.2K` / `+$0.03`이 붙어, 직전 질문이 늘린
양을 보여줍니다. 질문 하나에는 보통 여러 단계(파일 읽기, 명령 실행)가 있는데, 변화량은 그 전체를
합친 값이며 Claude가 작업하는 동안 계속 커집니다. 다음 질문이 값을 바꿀 때까지 유지되고,
`/compact` 후에는 음수(`-120.0K`)가 됩니다. Claude Code의 `prompt_id` stdin 필드가 필요하며, 없으면
마지막 단계 하나의 변화량만 보여줍니다. 축약 모드에서는 표시하지 않습니다.

Per-session state lives in `~/.claude/statusline-state/` (one small file per session, pruned after 7
days idle). `STATUSLINE_SHOW_DELTA=0` turns this off entirely.

세션별 상태는 `~/.claude/statusline-state/`에 저장됩니다 (세션당 작은 파일 하나, 7일간 변경 없으면
정리). `STATUSLINE_SHOW_DELTA=0`이면 완전히 꺼집니다.

### Compact Mode / 축약 모드

Claude Code >= v2.1.153 sets `$COLUMNS`/`$LINES` to the real terminal size before running the
statusline script (stdout is captured, so `tput cols`-style detection doesn't work from inside the
script). When `$COLUMNS` is narrower than `STATUSLINE_COMPACT_WIDTH` (default 80 — e.g. a portrait
tablet/mobile-style split terminal), the statusline automatically switches to a shorter layout:
directory basename only, no CLI version/output style/Mem on Line 1 (the model keeps only its effort level), no "Context" label word and a
narrower bar on Line 2, and Line 3 collapsed to just session cost/time + today's cost (no token
counts, no Week/Month, no cache hit rate/speed).

Claude Code >= v2.1.153는 스크립트 실행 직전에 `$COLUMNS`/`$LINES`를 실제 터미널 크기로 설정해줍니다
(stdout이 캡처되므로 `tput cols` 방식은 스크립트 내부에서 동작하지 않습니다). `$COLUMNS`가
`STATUSLINE_COMPACT_WIDTH`(기본값 80) 미만이면 — 예: 태블릿/모바일처럼 세로로 긴 분할 터미널 —
자동으로 축약 레이아웃으로 전환됩니다: 디렉터리는 basename만, Line 1의 CLI 버전/output style/Mem
생략(모델명 뒤에는 effort만 남음), Line 2는 "Context" 라벨 없이 좁은 바, Line 3는 세션 비용/시간 + 오늘 비용만 남기고 토큰
수·Week/Month·캐시 적중률/속도는 생략됩니다.

```
📂 myapp  main* ↑2 │ Opus 4.6 (high)
🧠 45.2K/200K [====----] 77%
💰 Sess $0.12 3h 42m │ Today $4.32
```

Older Claude Code (or when `$COLUMNS` is unset/non-numeric, e.g. manual testing) silently falls back
to the full layout shown above — same graceful-degradation contract as the rest of the script.

구버전 Claude Code이거나 `$COLUMNS`가 없을 때(수동 테스트 등)는 위의 전체 레이아웃으로 조용히
폴백됩니다 — 이 스크립트의 다른 부분과 동일한 graceful-degradation 원칙을 따릅니다.

**Resizing mid-session and live updates:** Claude Code re-runs the statusline script only on
[specific triggers](https://code.claude.com/docs/en/statusline): session start, a new assistant
message, `/compact` finishing, a permission-mode change, a vim-mode toggle, a change to the
`statusLine` command, a rate-limit window reaching its `resets_at`, or a warm prompt cache reaching its
`expires_at`. A bare terminal resize isn't one of them, so the layout can keep the old width until the
next trigger (confirmed by testing). The same applies to values that change with time while you're
idle: Session time remaining, Mem %, git changes made outside Claude, and fresh ccusage totals (they're
fetched in the background and appear on the following run). To keep these current, add
`refreshInterval` (seconds, minimum `1`) to `statusLine` in `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "refreshInterval": 2
  }
}
```

This re-runs the whole script every N seconds even while idle — about 0.1 s of git/jq work per run on
an M-series Mac — so pick the slowest interval you're happy with.

**세션 도중 리사이즈와 실시간 반영:** Claude Code는 정해진
[트리거](https://code.claude.com/docs/en/statusline)가 있을 때만 statusline 스크립트를 다시 실행합니다:
세션 시작, 새 assistant 메시지, `/compact` 완료, permission mode 변경, vim mode 토글, `statusLine`
명령 변경, rate-limit 윈도우의 `resets_at` 도달, prompt cache의 `expires_at` 도달. 터미널 폭만
바꾸는 것은 트리거가 아니어서 다음 트리거 전까지 이전 레이아웃이 유지될 수 있습니다(실측 확인).
유휴 중에 시간에 따라 바뀌는 값도 마찬가지입니다: Session 남은 시간, Mem %, Claude 밖에서 바꾼 git
변경, 새 ccusage 집계(백그라운드에서 받아 다음 실행 때 반영). 이 값들을 계속 최신으로 유지하려면
`~/.claude/settings.json`의 `statusLine`에 `refreshInterval`(초 단위, 최소 `1`)을 추가하세요(위 JSON
예시 참고). 유휴 중에도 N초마다 스크립트 전체가 실행되므로(M 시리즈 Mac 기준 실행당 git/jq 작업 약
0.1초) 만족할 수 있는 가장 긴 간격을 고르세요.

### Modify Progress Bar Width / 프로그레스 바 너비 수정

Find calls to `progress_bar` and change the width:

```bash
progress_bar "$pct" 20  # Context bar (default 20)
progress_bar "$pct" 10  # Session bar (default 10)
```

### Cache TTL / 캐시 유효시간

Modify `CACHE_TTL` variable (in seconds):
```bash
CACHE_TTL=120  # Default is 60 seconds
```

---

## How It Works / 작동 방식

1. **Context Calculation**: Reads `context_window` from stdin (Claude Code >= v17.2.0) as the primary source. Falls back to session JSONL files for older versions.
2. **Session Cost**: Reads real-time `cost.total_cost_usd` from stdin, with ccusage blocks data as fallback.
3. **Usage Statistics**: Integrates with [ccusage](https://github.com/anthropics/ccusage) for daily/weekly/monthly metrics.
4. **Caching**: Background caching prevents UI delays (60s TTL). Cache misses show a placeholder without blocking.
5. **Memory Indicator**: Reads system memory usage (macOS via `vm_stat`, Linux via `/proc/meminfo`).

---

## Troubleshooting / 문제 해결

### Statusline not showing / 상태줄이 표시되지 않음

1. Check if `statusline.sh` exists and is executable:
   ```bash
   ls -la ~/.claude/statusline.sh
   ```

2. Verify settings.json:
   ```bash
   cat ~/.claude/settings.json | jq '.statusline'
   ```

3. Restart Claude Code

### Usage data not showing / 사용량 데이터가 표시되지 않음

1. Install ccusage:
   ```bash
   npm install -g ccusage
   ```

2. Verify ccusage works:
   ```bash
   ccusage blocks --json
   ```

### Context showing "···" / 컨텍스트가 "···"로 표시됨

This is normal for new sessions. Context data appears after the first API response.

새 세션에서는 정상입니다. 첫 번째 API 응답 후 컨텍스트 데이터가 표시됩니다.

---

## Credits / 크레딧

- Inspired by [cc-statusline](https://www.npmjs.com/package/@chongdashu/cc-statusline)
- Uses [ccusage](https://github.com/anthropics/ccusage) for usage statistics

---

## License

MIT License - see [LICENSE](LICENSE)

---

## Contributing / 기여

Issues and pull requests are welcome!

이슈와 풀 리퀘스트를 환영합니다!

### Running tests / 테스트 실행

```bash
# Requires bats-core: brew install bats-core (or npm install -g bats)
bats tests/

# Requires shellcheck: brew install shellcheck
shellcheck statusline.sh configure.sh install.sh uninstall.sh scripts/*.sh bin/git-mr shell/git-prompt.sh tests/test_helper.bash
```
