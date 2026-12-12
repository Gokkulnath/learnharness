<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# No guessing

All design authority belongs to the human. **Never guess a design or implementation decision.** If anything is ambiguous — naming, behavior, data shapes, UX, defaults, scope boundaries, prompt wording — STOP and ask with the ask-user-question tool before proceeding. If you are "a little unsure," you are unsure: ask. A wrong guess is far more expensive than a question. Ask early, ask specific, one question per call.

Concretely: first investigate and plan rigorously (asking the user design questions along the way), get the plan approved by the user, and only then implement. Implementation should be mechanical execution of an approved plan — not interpretation.

# Fork workflow — all work goes to Gokkulnath/learnharness

This checkout is a personal fork of `amosblomqvist/learnharness`. These rules are permanent, apply to every change in this working copy, and override any default git habit or assumption from other instructions.

| Remote | URL | Use |
| --- | --- | --- |
| `origin` | https://github.com/Gokkulnath/learnharness.git | **Every change is pushed here.** |
| `upstream` | https://github.com/amosblomqvist/learnharness.git | Fetch only. Its push URL is `no_push`; never re-enable it. |

- Every commit made here belongs to the fork. Publish with `git push origin <branch>`; a bare `git push` already targets `origin`.
- Never push, force-push, or open pull requests against `upstream`. It is the source of incoming code, not a destination for work.
- Never rewrite published history on `origin/main` (`--force`, `push --force-with-lease`, `reset --hard` followed by a push). It is the long-lived branch of the running deployment.
- Do not add another push remote or change `origin`'s push URL without the human's explicit instruction.
- If authentication is missing or a push is rejected, stop and ask the human. Never fall back to pushing at an upstream URL copied from documentation.

## Keeping current with upstream

```sh
git fetch upstream
git merge upstream/main      # merge, do not rebase, so no force-push is ever needed
```

Resolve conflicts toward upstream's intent. Keep fork-only changes in their own commits, and explain in the commit body why the fork differs.

## Before pushing

- Run the checks proportionate to the change (`npm run typecheck`, `npm run lint`, `npm test`).
- Keep `data/`, `auth.json`, `chatgpt-credentials.json`, `github-copilot-credentials.json`, `xai-credentials.json` and `.env*` out of commits.
- Commit messages: short imperative summary; add a body only when the reason is not obvious.
