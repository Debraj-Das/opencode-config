---
description: Commit the work in this repo, then ask me before pushing
---

Commit the current repo, and ask me before anything leaves this machine.

My hint for the commit message (may be empty): $ARGUMENTS

Use this in any repo where we change code: one we already work in, or a new one
that we just put under git.

Follow the steps in order. Stop at the first problem and tell me.

1. Check the repo.
   - Show `git status --short --branch`.
   - If it is not a git repo: say so, and ask me if I want `git init`.
     Do not run `git init` until I say yes.

2. Choose the files.
   - Stage only the files we changed in this session.
   - Never run `git add -A` or `git add .`.
   - If you cannot tell which files are mine, show `git status --short` and ask.
   - If nothing changed, say "nothing to commit" and stop.

3. Scan for secrets before committing.
   - Passwords, tokens, API keys, private keys, `.env` files, `service.json`.
   - If anything looks like a secret: do not commit, show me the file, stop.

4. Write the message.
   - Use my hint above if I gave one, otherwise one short plain-English line.
   - Subject under 72 characters. No emoji.

5. Commit.

6. Ask before you push. Never push on your own.
   - Remote present: ask "push <branch> to <remote>?"
   - No remote: ask "no remote yet. give me the GitHub URL, or say local only."
   - Do not add a remote, and do not push, until I answer.

7. Only if I say yes to the push.
   - `git push -u origin <current branch>`
   - If it is rejected: stop and explain. Never force-push.
   - Never push tags or other branches unless I ask.

8. Report back, in this shape:
   - commit: `<short hash>` `<subject>`
   - pushed: `<branch>` to `<remote>` / or `no, local only`
   - left out: any file not staged, and why
