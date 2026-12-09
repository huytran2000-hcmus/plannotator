# Local GitLab 13 compatibility patch

This checkout is a local fork of Plannotator `v0.29.26` (detached at tag commit `6ff53f3b`). It builds the CLI installed at `~/.local/bin/plannotator`, which reports version `0.29.26-gitlab13.1`. The upstream CLI is backed up at `~/.local/bin/plannotator.backup-v0.29.26`.

## Why

Self-hosted GitLab 13.12 returns HTTP 404 for both `merge_requests/:iid/raw_diffs` and `merge_requests/:iid/diffs`. Upstream Plannotator reads only those two endpoints, so `/plannotator-review <MR URL>` fails on that server. GitLab 13 serves the same data from `merge_requests/:iid/changes`, as `{ changes: [...], overflow: boolean }`.

## What the patch changes

The changes are uncommitted in `packages/shared/pr-gitlab.ts` and `packages/shared/pr-gitlab.test.ts`.

- `fetchGlDiffEntries()` tries the paginated `/diffs` endpoint first. Only when `/diffs` fails with a 404 does it call `/changes`. Auth errors (401, 403) and server errors (5xx) are still reported and do not trigger the fallback.
- The function rejects a `/changes` response that is not JSON, has no `changes` array, has malformed entries, or has a non-boolean `overflow`.
- When `overflow` is `true`, the review is marked `patchIncomplete`. The existing check for files whose diff content was withheld still applies.
- Both `fetchGlMR()` (review loading) and the code that places inline comments use `fetchGlDiffEntries()`, so comment positions work on GitLab 13 too.
- Modern GitLab behavior is unchanged: `raw_diffs` is tried first, then `/diffs`.

## Rebuild and reinstall

Building needs Bun 1.4.4 or newer. The system Bun is 1.3.14 and must not be used. The last build used a checksum-verified Bun 1.4.4 extracted under the OpenCode temp directory. Download it again if that copy is gone; the SHA-256 values are in `scripts/ci-install-bun.sh`.

```bash
export PATH=<bun-1.4.4-dir>:$PATH
bun install --frozen-lockfile
bun run test:sandbox packages/shared/pr-gitlab.test.ts
bun scripts/require-bun.ts && bun run --cwd apps/review build && bun run build:hook && \
  bun build apps/hook/server/index.ts --compile --no-compile-autoload-dotenv --no-compile-autoload-bunfig \
  --no-compile-autoload-tsconfig --no-compile-autoload-package-json \
  --define '__CLI_VERSION__="0.29.26-gitlab13.1"' --outfile ./plannotator-gitlab13
```

Then copy `./plannotator-gitlab13` over `~/.local/bin/plannotator` and confirm the result with `plannotator --version`.

## Updating Plannotator

Running `plannotator.ai/install.sh` or any other upstream CLI update replaces the patched binary, and GitLab 13 reviews fail again. Before updating, check whether upstream now falls back to `/changes`. If it does not, check out the new tag here, carry these changes forward, rerun the tests above, and rebuild with a new version suffix such as `<version>-gitlab13.1`.

The OpenCode plugin `@plannotator/opencode@latest` is separate from the CLI and does not need this patch. The fix lives in the CLI that the plugin calls.
