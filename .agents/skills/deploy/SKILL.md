---
name: deploy
description: Deploy the current project (or a named one) to the TSS server — push to the Gitea remote (resolved by URL, not name), then pull and run `make deploy` on the server. Key auth only. All per-project deploy steps live in each repo's own `make deploy` target, never in this skill.
---

# Deploy

## Conventions

- Server is `$TSS` (exported in `~/.exports.local`), key auth, no password. Every ssh uses `-o BatchMode=yes`, and remote commands run via `bash -lc` (login shell → `.profile` → nvm) so nvm-installed node/npm/pm2 are on PATH; the script template below sources nvm explicitly anyway. The remote login shell is zsh — never rely on it being bash.
- Layout mirrors local: the server copy lives at `~/repos/<dir>`. The dir usually equals the repo name, occasionally not (local `docs` → server `doc`). Locate it: try the exact name, else list `~/repos/` on the server and take the obvious match; confirm with the user if ambiguous.
- Source of truth is the Gitea hosted on TSS itself. Which remote **name** it carries varies per project — `1dev` (when `origin` is the GitHub mirror) or `origin` itself; on the server side it is typically `origin` (`localhost:6611`). Resolve by URL, never by name, on both sides (`git remote -v` locally, `git -C ~/repos/<dir> remote -v` on the server): the deploy remote is the one whose URL points at the Gitea (host `$TSS`, port 6611; `localhost:6611` seen from the server side). GitHub is the public mirror; deploys never read from it.
- **Every deployable repo defines `make deploy`** — the single canonical entry point, living in the project's own makefile. It owns everything project-specific: the build, and how the app comes back up (`pm2 reload` of a long-running server, `pm2 restart` of a build-in-start chain like doc's, artifact handling, first-time `pm2 start`…). It must be safe to re-run. This skill never encodes per-project details — when a repo lacks the target, add it to that repo, not here.

## Workflow

1. Resolve the project: the repo root of the cwd (or the name given as argument). Record the current rev — `git rev-parse --short HEAD` — as the "from" revision. Check the server copy too (`git status --porcelain`, current rev) before touching it.
2. Resolve the deploy remote (local side): run `git remote -v` and pick the remote whose URL points at the TSS Gitea — usually named `1dev`, sometimes `origin`. Push the current branch to it (`git push <remote>`; the `p1` alias only applies when it is named `1dev`).
3. On the server: pull, then run the project's deploy target. **Pass the script base64-encoded as a single argument with stdin closed** — never as a raw multi-line argument and never on stdin (see Notes). Substitute `<dir>`, `<remote>`, `<branch>`:

```bash
script=$(cat <<'EOF'
set -e
export NVM_DIR="$HOME/.nvm"; [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
cd ~/repos/<dir>
echo "from=$(git rev-parse --short HEAD)"
git pull --ff-only <remote> <branch>
make deploy
echo "to=$(git rev-parse --short HEAD)"
pm2 ls
EOF
)
B64=$(printf %s "$script" | base64 -w0)
ssh -o BatchMode=yes "$TSS" "bash -lc \"\$(echo $B64 | base64 -d)\"" < /dev/null
```

4. Verify and report: the trailing markers printed (`from=`/`to=`/`pm2 ls` — the exit code alone proves nothing, see Notes); `pm2 ls` shows the app online with fresh uptime; report the from→to revs; hit the entry URL if the project has one; glance at `pm2 logs <name> --lines 30 --nostream` for errors from this boot (the log files are append-only across restarts — check timestamps before blaming the deploy).

## Notes

- `git pull --ff-only` (the default in `.gitconfig`) fails loudly if the server copy drifted — on purpose. The server copy is disposable; inspect before force-resetting.
- Never pipe the pull through `tail`/`tee` without `set -o pipefail` — a failed pull (wrong remote name, drift) gets masked and `make deploy` runs on a stale tree. Battle scar: a server clone named its Gitea remote `origin`, the pull failed silently behind a pipe, and make reported "No rule to make target 'deploy'".
- **Never pass a multi-line script as a separate ssh argument** — `ssh $TSS bash -lc '<multiline>'` is broken: ssh joins its arguments with spaces into one command string, so the remote shell hands `bash -lc` only the *first line* and runs the rest itself, line by line. `set -e` degrades to a bare `set` that **dumps the whole server environment, secrets included, into your output**; the remaining lines run under the remote non-interactive shell with no `set -e` and no nvm (`npm`/`pm2` not found); ssh still exits 0. Battle scar (2026-12-19, langvis): `make build` failed with "npm: No such file or directory", the script carried on, exit 0 — and the leaked env had to be scrubbed from the local log. If it happens anyway: delete the captured log at once.
- **Never feed the script on stdin** — `… | base64 -d | bash -l` loses the tail: child processes inherit stdin and the first `npm run build` / `make` swallows whatever is left of it, bash hits EOF and exits 0, and every command after it is silently skipped. Battle scar: `make build` ran, `make bundle` and the end marker never did, exit 0.
- Hence the form above: base64 has no shell metacharacters, so it survives the remote shell's re-parsing; the decoded script arrives as one `bash -lc` argument; `< /dev/null` leaves nothing for children to read. Always end with a marker line and check it printed.
- Writing a `make deploy` for a new repo: typically `build + pm2 reload <name>` (zero-downtime for a long-running server) or `pm2 restart <name>` when the build lives inside the pm2 start chain; first-time apps need a one-off `pm2 start <cmd> --name <name>` before reload works.
- Long builds: run them in a **detached tmux session** instead of holding the ssh line. Same rule — put the script in a file on the server first, don't inline it into the tmux command string:

```bash
ssh -o BatchMode=yes "$TSS" "echo $B64 | base64 -d > ~/deploy-<name>.sh" < /dev/null
ssh -o BatchMode=yes "$TSS" "tmux new-session -d -s deploy-<name> \"bash -l ~/deploy-<name>.sh > ~/deploy-<name>.log 2>&1; echo exit=\\\$? >> ~/deploy-<name>.log\"" < /dev/null
ssh -t "$TSS" 'tmux a -t deploy-<name>'   # attach to watch or intervene
```

  Then confirm the `exit=` line landed in the log. Unlike nohup, the output stays in a live terminal you can re-enter.
