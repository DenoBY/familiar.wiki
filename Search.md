English · [Русский](Search-(RU))

Kitten for [kitty](https://sw.kovidgoyal.net/kitty/): an IDE-style **Find in
Files** overlay. Type a query — results appear live as `git grep` runs under
the debounced input: a file tree with match counts on the left, the selected
file with syntax highlighting and match navigation on the right. Open the match
in your editor or copy a `@path#L42` reference for a Claude prompt.

The query `angle`: the tree with per-file match counts, the current match
highlighted in the preview, the match counter in the footer:

<!-- SCREENSHOT img/search.png
  Стенд:    python3 tools/demo_stand.py --dir /tmp/familiar-demo
  Запуск:   CLAUDE_CONFIG_DIR=/tmp/familiar-demo/claude /Applications/kitty.app/Contents/MacOS/kitty --detach -d /tmp/familiar-demo/repo
  Окно:     150×45 ячеек, тема ghostty
  Клавиши:  Cmd+Shift+F → набрать `angle` → Enter
  В кадре:  заголовок с запросом и «9 matches in 3 files», дерево sundial с +4/+2/+3,
            core.py справа с подсвеченным первым совпадением, счётчик n/N 1/4
-->
![search — Find in Files with live git grep](img/search.png)

The two-pane mechanics are the same base class as [review](Review) and
[log](Log); here a live query line and the `git grep` backend are added.

## What it can do

- **Live search** as you type (from 2 characters, with a short debounce);
  `Enter` keeps the query and moves focus to the results.
- **`git grep` backend**: respects `.gitignore`, sees **untracked** files,
  skips binaries. Works in any git repository — Claude Code not required.
- **Smart-case**: an all-lowercase query is case-insensitive; any capital
  letter makes it exact.
- **Regex mode** (`x`): the query becomes a POSIX extended regex
  (`git grep -E`); a bad pattern shows git's error instead of "no matches".
- **File tree with match counts** — same folding/navigation as review;
  "noisy" folders (`node_modules`, `vendor`, …) are hidden until `u`.
- **Preview with matches**: the whole file with syntax highlighting; `n`/`N`
  and `[`/`]` jump between matches, the current one is highlighted.
- **Open in editor** (`e`) at the current match line — GUI IDEs open next to
  the overlay, terminal editors open in a kitty tab.
- **Copy for Claude**: `⌘c` — `@path` in the tree, the selection or current
  line in the preview; `⌘shift+c` — `@path#L42`.
- A cap of 2000 matches keeps huge result sets responsive (the header says
  when it kicks in).
- Russian keyboard layout for shortcuts (by key position).

The project folder and git root are determined from the `cwd` of the window the
hotkey is pressed in.

## Setup

```sh
familiar enable search
```

Reload the config with `Cmd+Ctrl+,` (macOS) or restart kitty. Open with:
`cmd+shift+f`.

Minimal fallback — a manual `map` in `~/.config/kitty/kitty.conf` (or an
include file):

```conf
map cmd+shift+f kitten /path/to/familiar/plugins/search.py
```

Unlike `familiar enable`, this bare map lacks the toggle-to-close behavior, the
guard against re-opening the overlay on top of itself, the full-screen open
from a split (the `stack`-layout switch), the Cyrillic key duplicates, and the
`cmd+c` / `cmd+shift+c` pass-through for copying inside the overlay.

## Keys

**Query line** (active on open; `/` returns to it)

| Key | Action |
|---|---|
| typing | live search from 2 characters |
| `Enter` | keep the query, focus the results |
| `⌃w` / `⌃u` | erase word / erase all |
| `Esc` | cancel the edit — the executed search stays |

**File tree**

| Key | Action |
|---|---|
| `↑/↓` | navigate files (preview on the right updates) |
| `g` / `G` | first / last file |
| `Enter` `→` `Tab` | open the file view (lands on a match) |
| `Space` | collapse/expand folder |
| `n` / `N` | next / previous match in the current file |
| `/` | edit the query |
| `x` | regex mode on/off |
| `r` | rescan (rerun the search) |
| `u` | show/hide "noisy" folders (`.idea`, `node_modules`, …) |
| `⌘c` | copy `@path` of the file/folder |
| `e` | open the file in the editor at the current match |
| `Esc` `q` `⌃c` | quit |

**File view** (`Enter`/`→`/`Tab` from the tree)

| Key | Action |
|---|---|
| `↑/↓` | cursor over lines |
| `n` / `N`, `[` / `]` | previous / next match |
| `g` / `G` | to start / end of file |
| `PgUp` `PgDn` | scroll |
| `h` / `l` | horizontal scroll (long lines) |
| `/` | edit the query |
| `⌘c` | copy the selection (or the line under the cursor) |
| `⌘shift+c` | copy `@path#L42` (`#L42-58` for a selected range) |
| `e` | open in the editor at the current match |
| `←` `Tab` | back to the tree |
| `Esc` | clear selection → back to the tree → quit |

**Mouse**: click a file to preview it, wheel scrolls the pane it's over,
drag selects text in the preview (as in review).

File "noise" folders — as in [review](Review). Like log, search is
**read-only**: it never modifies the working tree.

## Working with Claude Code

Found the spot the agent should change? Point Claude Code at it without
describing it in words:

- `⌘c` copies the **@-mention** `@path/to/file.py` (in the tree) or the
  **selection / line under the cursor** (in the preview).
- `⌘shift+c` copies `@path/to/file.py#L42`, or `#L42-58` when a range of lines
  is selected with the mouse.

Paths are relative to the repository root, the way Claude Code expects them.
Search → land on the match → `⌘shift+c` → `Cmd+V` into the prompt.

`review` and `log` also don't need Claude Code — together they work as plain
git overlays for any terminal workflow.
