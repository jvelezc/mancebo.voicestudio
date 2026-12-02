# Pull request guide for AI coding agents

Give this file to your coding agent before it starts. Each rule links to its
source in [CONTRIBUTING.md](CONTRIBUTING.md) or [CLAUDE.md](../CLAUDE.md).

## Mancebo fork checks

Routine checks use standard GitHub-hosted Linux and Windows runners for
backend, desktop, packaging, contracts, and security. Android builds use
Linux. Run the mobile workflow manually to validate iOS. Mac and iOS release
workflows run for their release events or manual dispatch.

Merge internal pull requests once **Tests (backend + frontend)** and the
applicable security checks pass.

## Pull request steps

1. **Sign the CLA for upstream pull requests.** This applies when the pull
   request targets `debpalash/VoiceStudio`. Internal pull requests in
   `jvelezc/mancebo.voicestudio` use the fork's regular review and CI.
   For upstream work, the person submitting posts this exact line,
   on its own line, as a new comment on the
   [signing issue (#2586)](https://github.com/debpalash/VoiceStudio/issues/2586)
   or on the pull request. Until then the pull request stays a draft and CI waits.
   ```text
   I have read the VoiceStudio CLA 1.0 and I hereby sign it.
   ```
   ([Contribution licensing](CONTRIBUTING.md#contribution-licensing))
2. **Start from the latest `main`.** Fetch `main` from the repository that
   will receive the pull request, branch from it, and synchronize again before
   you push. For a change to the Mancebo fork, use the fork's `main`.
3. **One focused change.** One fix or feature per pull request; no giant or
   mixed pull requests. ([Pull Requests](CONTRIBUTING.md#pull-requests))
4. **Fix the root cause.** Fix the whole class of the bug, not one symptom, and
   add a regression test that fails before the fix and passes after it.
   ([Fix quality](../CLAUDE.md#conventions))
5. **Run the guard tests locally** before you push:
   ```bash
   bun install --frozen-lockfile
   uv run pytest tests/ -q -n auto
   uv run pytest backend/tests/ -q
   bun run check:electron
   bun run --cwd electron locale:check
   ```
   ([Testing](CONTRIBUTING.md#testing))
6. **No formatter churn.** Don't run a formatter over files; change only the
   lines you need, in the file's existing style. ([Code Style](CONTRIBUTING.md#code-style))
7. **UI strings go through i18n,** with the key in every locale file, translated.
   No hardcoded non-English text. ([Quality gates](CONTRIBUTING.md#quality-gates-your-pr-must-pass))
8. **Update the docs in the same pull request** when behaviour they describe
   changes. ([Docs-sync](../CLAUDE.md#conventions))
9. **Add a changelog fragment** for user-visible changes:
   `changelog.d/<PR#>.<type>.md`, one line ending with `(#<PR#>)`. Don't edit
   `CHANGELOG.md`. ([changelog.d](../changelog.d/README.md))
10. **Commit under the contributor's own identity only.** No AI
    `Co-authored-by:` trailers, no "Generated with" lines, no agent session
    links, in commits or the pull request description.
    ([Contributing with AI agents](CONTRIBUTING.md#contributing-with-ai-agents))
11. **Nothing leaves the user's machine without consent.** Add no new network
    calls; the app must work offline with every prompt declined.
    ([Local-first](CONTRIBUTING.md#quality-gates-your-pr-must-pass))
12. **Every new feature needs a tested fallback** to the working path, used
    automatically, with the reason logged.
13. **Never commit secrets,** tokens, local paths or machine details.
14. **Resolve the review bots before asking for review.** Read every
    CodeRabbit and Greptile comment; fix real findings and reply to the rest.
    ([What code review looks like](CONTRIBUTING.md#what-code-review-looks-like))
