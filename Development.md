English · [Русский](Development-(RU))

## Hacking on familiar

The Homebrew build is for everyday use. To work on familiar, clone the repo and
point your config at the checkout, then restore the released build when you're
done — all on your working `~/.config/kitty`:

```sh
brew tap denoby/familiar https://github.com/DenoBY/familiar
brew install denoby/familiar/familiar
familiar enable --all          # everyday use — the released build

git clone https://github.com/DenoBY/familiar && cd familiar
./bin/familiar enable --all    # switch your live config to this checkout
# edit plugins/**, reload kitty (Cmd+Ctrl+,) to see your changes

familiar enable --all          # switch back to the Homebrew build
```

Both the Homebrew `familiar` and the repo `./bin/familiar` write the same
`~/.config/kitty/familiar.conf`, so switching is just re-running the other one —
no duplication, nothing to clean up. `familiar` bakes absolute paths from wherever
it runs: the brew build points at `/opt/homebrew/opt/familiar/libexec`, the checkout at
your clone. `familiar status` prints `wired root:` — the installation kitty
actually runs — next to the `app root:` of the copy you invoked, and warns when
the two differ; `familiar disable` removes it entirely.

## Tests

Standard-library `unittest`, no external dependencies, run outside kitty:

```sh
python3 -m unittest discover -s tests -t tests
```

What's covered is in `tests/README.md` in the repo. Style is checked with
`ruff check .` (configured in `pyproject.toml`).

## The app icon

`config/icon/familiar.svg` is the source; `kitty.app.icns` (what `familiar
enable` copies into the kitty config directory) and `familiar.png` (the logo in
the README) are generated from it with `librsvg` + `iconutil`:

```sh
brew install librsvg
cd /path/to/familiar && rm -rf /tmp/familiar.iconset && mkdir /tmp/familiar.iconset
for spec in "16 icon_16x16" "32 icon_16x16@2x" "32 icon_32x32" "64 icon_32x32@2x" \
            "128 icon_128x128" "256 icon_128x128@2x" "256 icon_256x256" \
            "512 icon_256x256@2x" "512 icon_512x512" "1024 icon_512x512@2x"; do
  size=${spec%% *}; name=${spec##* }
  rsvg-convert -w $size -h $size config/icon/familiar.svg -o /tmp/familiar.iconset/$name.png
done
iconutil -c icns /tmp/familiar.iconset -o config/icon/kitty.app.icns
rsvg-convert -w 512 -h 512 config/icon/familiar.svg -o config/icon/familiar.png
```

`disable` recognises its own icon by comparing the bytes with the source, so
regenerate both files together — an `.icns` that no longer matches what was
installed is left in place as "the user's own".

## The demo stand


Every screenshot in this wiki is taken on a reproducible **demo stand** — a
generated git repo with photogenic history and uncommitted changes (for
`review` and `log`) plus a fake Claude Code storage with live sessions and a
rich transcript (for `session`). Regenerate it any time the UI changes and
retake the shots:

```sh
python3 tools/demo_stand.py --dir /tmp/familiar-demo    # --wipe to recreate
```

Then launch a dedicated kitty instance pointed at the fake storage:

```sh
FAMILIAR_THEME=ghostty CLAUDE_CONFIG_DIR=/tmp/familiar-demo/claude \
  /Applications/kitty.app/Contents/MacOS/kitty --detach \
  --config <checkout>/config/kitty.conf --directory /tmp/familiar-demo/repo
```

(The environment variables must reach the kitty *process* — the kittens inherit
them from there, so launching from a shell is the simplest way. `--config` keeps
the instance off your live `~/.config/kitty`: shots are taken in the default
`ghostty` theme, and a personal `env FAMILIAR_THEME=darcula` baked into
`familiar.conf` would otherwise repaint every frame.)

All wiki frames are shot at a window of 150×45 cells (the gif is stitched from
equally sized ones). The darcula frame is the exception: a second instance with
`FAMILIAR_THEME=darcula` and one more `--config <checkout>/config/look/darcula.conf`
after the first.

Inside that window:

- `Cmd+Shift+S` — **session**: three projects; the `repo` project has a `busy`
  and a `waiting` live session, a `◆` background agent, a custom-titled
  session, and a rich transcript ("Fix sunset rounding bug") for the preview.
- `Cmd+Shift+R` — **review**: the tree shows every status (staged `utils.py`,
  modified `core.py` / `test_core.py`, renamed `app.py`, untracked
  `notify.py`); the `core.py` diff has word-diff lines
  (`int(raw_minutes)` → `round(raw_minutes)`) and symbols for go-to-definition
  (`normalize_degrees`, `minutes_to_time` live in `utils.py`).
- `Cmd+Shift+L` — **log**: ~18 commits, a `--no-ff` merge of
  `feature/moon-phase`, and an unmerged `feature/timezones` (press `a` for all
  branches, `i` for the details panel).
