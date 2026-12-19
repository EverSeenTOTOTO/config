# My dotfiles and configs

Dotfiles and toolchain setup for my Linux machines. Setup is driven by the [`land`](.agents/skills/land/SKILL.md) skill — agent-friendly and idempotent.

## Quick start (new machine)

Bootstrap is manual by necessity — the skill that automates setup has to be placed by hand first:

1. **Prepare an agent tool**: [Claude Code](https://claude.com/claude-code) or any agent that can consume skills, plus `git`.
2. **Clone the repo** — any path you like:

   ```bash
   git clone git@github.com:EverSeenTOTOTO/config.git <repo>
   ```

3. **Place the skills** where your agent looks. They are tool-agnostic under `.agents/skills/` — for Claude Code, symlink at least `land`:

   ```bash
   cd <repo>
   mkdir -p ~/.claude/skills
   ln -s "$PWD/.agents/skills/land" ~/.claude/skills/land
   ```

4. **Run `/land`** from inside the repo (the skill detects it via the cwd, falling back to `~/repos/config`). It links the remaining skills, checks prerequisites, copies the dotfiles, and lets you pick which domains to install. Everything is idempotent — re-run any time, e.g. after pulling config changes.

## Skills

Six top-level skills live in [`.agents/skills/`](.agents/skills/), deployed by symlinking into `~/.claude/skills/`. One-liners here — details live in each `SKILL.md`:

- **`/land`** — machine bootstrap; `/land <domain>` runs a single domain
- **`/deploy`** — ship a project to the server: push 1dev, pull+build on the server, reload pm2
- **`/spec`** — write a product spec in product language: a feature's baseline `spec.md` or a change under `changes/`; a small change as one combined spec+tech doc
- **`/tech`** — write the design a newcomer can implement from: `tech.md` (overview + backend), `tech.api.md` (the contract), `tech.frontend.md` (the client)
- **`/code-review`** — review a diff against its spec and tech, reading the docs as of that revision; run the project's lint and tests; walk a lead's heuristics
- **`/archive`** — fold shipped changes back into the baseline and move them to `archive/`

The four SDD skills share one map, [`spec/flow.md`](.agents/skills/spec/flow.md) — steps, artifacts, gates. `/code-review` shadows the bundled skill of the same name; the bundled `/review` stays available.

## Scripts

- **`boot.sh`** — boot-time services: pm2 apps (clash) + pdf rsync to `$TSS`, logged to `~/.cache/boot.log`. Idempotent (re-running skips what's already up) and self-contained (bootstraps `$TSS`/nvm-`pm2`, so it works from session autostart with no login shell). `/land` links it to `~/.local/bin/boot`.

## Layout

```text
.
├── .agents/skills/              # agent skills, tool-agnostic by design
│   ├── land/                    #   /land — machine bootstrap, one dir per domain
│   ├── deploy/                  #   /deploy — push 1dev, build on server, reload pm2
│   ├── spec/                    #   /spec — product spec; flow.md maps the SDD steps
│   ├── tech/                    #   /tech — design: backend, api contract, frontend
│   ├── code-review/             #   /code-review — diff vs spec/tech; heuristics/ per category
│   └── archive/                 #   /archive — absorb shipped changes into the baseline
├── .config/
│   ├── nvim/                    # full nvim distro (core/plugins/config)
│   └── pip/
├── boot.sh                      # boot-time services (clash + pdf rsync) → ~/.local/bin/boot
├── .zshrc / .profile / .exports / .aliases    # shell
├── .vimrc / .tmux.conf / .inputrc             # terminal & editor
├── .gitconfig / .gitignore                    # git — repo .gitignore doubles as the global excludes file
├── .clang-format / .stylua.toml               # formatter styles
├── .bashrc / .npmrc / .yarnrc                 # tool defaults
├── .ssh/                        # never copied by /land
└── README.md
```

Notes:

- `~/.profile` also sources `~/.exports.local` etc. — machine-specific overrides live there, never in the repo
- `/land` symlinks every skill from the repo into `~/.claude/skills` — new skills get linked on the next `/land` run — and `boot.sh` into `~/.local/bin/boot`
- `keybindings.json`, `settings.json`, and `.luarc.json` are per-machine and are intentionally not copied by `/land`
