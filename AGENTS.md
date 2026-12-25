# AGENTS.md

## Commits and releases

- Commits follow Conventional Commits. `fix`, `feat`, `perf` and `revert` publish a release, so use them only when what consumers get changes: `dist`, or a field of `package.json` that affects installing or loading the package, such as `peerDependencies`, `exports`, `main`, `module`, `types`, `unpkg` or `jsdelivr`. Otherwise, including for development-only changes to `package.json` such as to `devDependencies` and `scripts`, use `test`, `docs`, `chore`, `refactor`, `ci` or `build`. A `revert:` commit must keep the line `This reverts commit <hash>.` in its body to publish a release, and takes no scope, because `revert(scope):` does not publish one either.
- Pull requests are merged by rebase, so every commit message reaches `main` and counts towards the release. Make no "address review" commits; amend instead.
- Make a breaking change only when the issue asks for it, because it publishes a major release, and mark it with `!` and a `BREAKING CHANGE:` footer.
- Never write a bare `#123` in a commit body, because it links and notifies from every commit that carries it; write the full URL. `Closes #123` goes in the pull request body only.
- Keep the release job in `.github/workflows/main-ci.yml`: npm trusted publishing is bound to that file name.

## Checks

- Never use `--no-verify`. The pre-commit hook runs lint, typecheck, build, tests and the documentation build, and may take minutes; after `npm ci --ignore-scripts`, enable it with `git config core.hooksPath .githooks`.
- Run `npm run build` before `npm test`: the tests do not build, and the integration tests load `dist`.
- Add every new test suite to the `test` script, because CI runs tests only through `npm test`.
- Add a `describe` line in `test/specs/fixtures.spec.js` for each new directory under `test/fixtures/`, or its fixtures never run.
- Add new paths to `files.includes` in `biome.json`, or lint skips them.
- Explain a changed reference image in the pull request and never regenerate one silently, because it means the output changed. Regenerate with `npm run fixtures:update`, in the `mcr.microsoft.com/playwright:v<version>-noble` image matching the installed Playwright.

## Code and documentation

- Read controller options in `update()`, never in `parse()`: Chart.js parses before it rebuilds the options.
- Change the matching spec in `openspec/specs/` when behaviour changes; `openspec/changes/archive/` is the record of past changes.
- After changing how a circle is drawn, run `npm run docs:picture` and look at the result; no check notices a stale front page picture.
- Write all text in English, for a reader who knows nothing of the task.
