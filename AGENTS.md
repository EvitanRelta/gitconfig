# AGENTS.md

## Architecture

Dotfiles repo. `init.sh` symlinks `.git_aliases/`, `.gitconfig`, `.vim/` and `.vimrc` into `~/`, appends lines to `~/.bashrc` and `~/.inputrc` that load this repo's copies, creates (or appends to) `~/.bash_profile` to load `~/.profile` (if present) and `~/.bashrc`.

Key files: `.gitconfig`, `.bashrc`, `.inputrc`, `.vimrc`, `.vim/`

`bin/` holds wrapper scripts (e.g. `bin/git-graph`, which pages git-graph through `less`); `.bashrc` prepends it to `PATH`. `bin/lib/` holds their non-executable helpers (e.g. `git-graph-wrap.pl`, which wraps git-graph's output and continues the graph beside wrapped lines); it isn't on `PATH`.

`.gitconfig` sets a global `core.hooksPath` to `.git_aliases/.hooks/`, whose Perl `commit-msg` rejects titles over 100 chars and rewraps bodies to 100 columns. Git then ignores each repo's `.git/hooks/`, so `commit-msg` runs the repo's own `commit-msg` and warns about its other hooks.

If `difft` (difftastic) is on `PATH` when `.bashrc` loads, `.bashrc` sets `GIT_EXTERNAL_DIFF=difft` and wraps `git` so `show`/`log` get `--ext-diff`. difft is optional.

## Git aliases

Each alias is a directory under `.git_aliases/<name>/` containing:
- `script.sh` — the executable (sources `.common.sh` for `--docs` flag handling and `GIT_PREFIX` cd)
- `docs.md` — documentation that gets assembled into root `README.md`

### Adding a new alias

1. Create `.git_aliases/<name>/script.sh` and `.git_aliases/<name>/docs.md` (use `.git_aliases/.template/` as a starting point)
2. Add an entry in `.gitconfig` under `[alias]`
3. Add bash completions in `.bashrc` if the alias takes arguments
4. Run `bash .git_aliases/generate_readme.sh` from within `.git_aliases/` to regenerate `README.md`

### Adding a new helper function

Same pattern but lives under `.git_aliases/.helper_functions/<name>/`.

## Critical details

- **README.md is auto-generated** — never edit it directly; run `generate_readme.sh` after changing any `docs.md`
- **`con_` directory** — Windows can't have folders named `con`, so the `con` alias lives in `con_/`
- **No submodules** — the repo must work on offline PCs, so vim colours/plugins are vendored. `.vim/colors/` only holds `codedark` (the one scheme in use; source commit in its header). `.vim/pack/plugins/start/` holds `itchyny/lightline.vim` @ `255f61d` (only the `deus` theme) and `Raimondi/delimitMate` @ `becbd2d`, with docs' `tags` pre-generated
- **`.git_aliases/.common.sh`** — sourced by all alias scripts; handles `--docs` flag display and `GIT_PREFIX` directory handling