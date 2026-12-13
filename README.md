# OpenCode config

This is my personal, global OpenCode setup. OpenCode reads this folder for every
project I open, so the rules here apply everywhere.

The repo exists for two reasons:

1. Back up the setup, so a dead laptop does not cost me my instructions.
2. Move the same setup to a second machine in a few minutes.

## What is inside

| File | What it does |
| --- | --- |
| `AGENTS.md` | My working rules. The agent reads this before every task. |
| `opencode.jsonc` | Settings: default model, the `heavy` agent, the MCP servers. |
| `commands/commit.md` | The `/commit` command. Commit first, ask before pushing. |
| `skills/cpp-practice/SKILL.md` | The C++ / DSA practice coach skill. |
| `.gitignore` | Keeps secrets and junk out of git. |
| `README.md` | This file. |

## How I use it

### Picking the model

- Everyday work runs on **DeepSeek V4.1 Flash 1017**. It is the default, so I do
  nothing.
- Heavy work runs on **Kimi K3.1 Pro**. I get it by asking for the `heavy`
  agent, or by telling the agent the task is heavy.

"Heavy" means big refactors, architecture, hard debugging, or long tasks.

A bad habit to avoid: the agent must never say it switched models when it did
not. If the model name matters, I check it.

### Committing

Nothing gets committed unless I type `/commit`. That is deliberate. I want the
final say on every commit and every push.

`/commit` does this, in order:

1. Shows `git status`.
2. Stages only the files changed in that session. Never `git add -A`.
3. Scans those files for secrets. Stops if anything looks like one.
4. Writes a short message. I can pass a hint: `/commit fixed the parser`.
5. Commits.
6. **Asks** before pushing. Remote present, it asks to push. No remote, it asks
   for the GitHub URL.
7. Pushes only if I say yes. Never force-pushes.

### The C++ skill

Ask for it when I want help on a DSA problem. It gives hints first, not full
solutions.

## Setup on a new device

### 1. Install OpenCode

Follow the official instructions at <https://opencode.ai/docs>. Check it runs:

```sh
opencode --version
```

### 2. Sign in to the provider

The models here come from **OpenCode Go**. Sign in once, on the new machine:

```sh
opencode auth login
```

This is a per-machine step. It is not in the repo, on purpose.

### 3. Clone this repo into the right place

OpenCode reads `~/.config/opencode`. Clone straight into it:

```sh
git clone git@github.com:Debraj-Das/opencode-config.git ~/.config/opencode
```

If the folder already exists, move it aside first:

```sh
mv ~/.config/opencode ~/.config/opencode.bak
git clone git@github.com:Debraj-Das/opencode-config.git ~/.config/opencode
```

### 4. Recreate `service.json`

OpenCode keeps a local file, `~/.config/opencode/service.json`, in this folder.
It holds one field, `password`, and it is git-ignored because it is a secret.

Two ways to get it back:

- Copy it from the old machine over `scp`, or
- Start OpenCode on the new machine and let it create the file again.

Either way: never commit it, never paste it in a chat, never put it in an issue.

### 5. Fix the two hardcoded paths

`opencode.jsonc` names the `bunx` and `browse` programs by full path. Those
paths contain my username, so they are wrong on a machine with a different
username. Check what the new machine actually has:

```sh
which bunx
which browse
```

Then edit `opencode.jsonc` and replace `/home/debraj/...` with the real paths.
There are three places to change:

- `mcp.servers.playwright.command[0]`
- `mcp.servers.browse.command[0]`
- `mcp.servers.browse.cwd`

If a program is missing, either install it or delete that MCP server block.
OpenCode starts fine without them.

### 6. Start OpenCode and check

```sh
cd ~/some-project
opencode
```

Then confirm three things:

- `/commit` appears when I type `/`.
- The `heavy` agent is listed.
- The MCP servers connect. `context7` needs no setup. The other two need the
  programs from step 5.

## What is not in this repo, and why

| Left out | Why |
| --- | --- |
| `service.json` | Holds a password. Secrets do not belong in git. |
| `~/.local/share/opencode/` | Chat history and session data. Large, private, not config. |
| `~/.config/ai.opencode.desktop/` | Desktop app cache. Hundreds of MB, changes constantly. |
| Binaries (AppImage, `browse`, `bun`) | Installed per machine. Git is for text. |
| Logs | Noise. |

The desktop app look (AMOLED black theme, Fira Code font) is also not here. I set
that by hand in the app settings.

## Changing the setup

1. Edit the file here.
2. Try it in a fresh OpenCode window.
3. If it works, run `/commit` and let the agent ask about the push.

If a change breaks things, `git checkout -- <file>` puts the file back.

## Troubleshooting

**`/commit` is missing.** Check the file is `commands/commit.md`, with `commit`
as the name. Restart OpenCode.

**An MCP server will not start.** Almost always step 5: a wrong path in
`opencode.jsonc`. Run `which` for that program and compare.

**`opencode auth login` is rejected.** That is the provider, not this repo.
Nothing here can fix it.

**The models are missing from the picker.** The provider is not signed in. Do
step 2 again.
