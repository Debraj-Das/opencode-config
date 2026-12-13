---
description: Commit the changes in this repo, and push the branch when a remote exists
---

Commit the current repo safely, then push if it has a remote.

My hint for the commit message (may be empty): $ARGUMENTS

Follow these steps in order. Stop at the first problem and tell me.

1. Check the repo.
   - If `git rev-parse --is-inside-work-tree` fails, say "this is not a git repo" and stop.
   - Show `git status --short --branch`.

2. Choose the files.
   - Stage only the files that were changed in this session.
   - Never run `git add -A` or `git add .`.
   - If you cannot tell which files are mine, show `git status --short` and ask me.
   - If nothing is staged and nothing changed, say "nothing to commit" and stop.

3. Scan for secrets before you commit.
   - Look for passwords, tokens, API keys, private keys, `.env` files.
   - If anything looks like a secret, do not commit. Show me the file and stop.

4. Write the message.
   - If I gave a hint above, use it as the subject line.
   - Otherwise write one short line in plain English saying what changed.
   - Keep the subject under 72 characters. No emoji.

5. Commit.

6. Push, only if a remote exists.
   - Check with `git remote`.
   - Remote present: `git push -u origin <current branch>`.
   - No remote: do not push. Say "committed locally, no remote".
   - If the push is rejected, stop and explain. Never force-push.
   - Never push tags or other branches unless I ask.

7. Report back, in this shape:
   - commit: `<short hash>` `<subject>`
   - pushed: `<branch>` to `<remote>` / or `no, local only`
   - left out: any file you did not stage, and why
