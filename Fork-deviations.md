# Fork deviations

## Release base

On October 13, 2026, fork `main` moved to upstream's latest published stable release, [`v0.11.2`](https://github.com/getpaseo/paseo/releases/tag/v0.11.2).
The release commit is `759532509`. The fork also retains the upstream tag.

At the start, `origin/main` and `upstream/main` both pointed to `e135e9c10`.
Local `main` pointed to `5293ddac3`, an older upstream commit.
Neither main ref contained fork-only commits.
The fork now excludes upstream development commits after `v0.11.2`.

The local backup refs are:

- `backup/main-20261013-215404`: previous local `main`.
- `backup/origin-main-20261013-215404`: previous fork `origin/main`.

The update used an explicit force-with-lease against the recorded remote commit.
No changes were pushed to upstream.

## Deviation 1: local agent instructions

Commit [`94e94c7c2`](https://github.com/kumekay/paseo/commit/94e94c7c2bb300098d351799bcced4de3c63c9a9) adds `AGENTS.local.md` to `.gitignore`.
The instruction file remains local and untracked.
This is the first commit above the release tag.

## Deviation 2: automatic OpenAI speech language detection

[PR #2](https://github.com/kumekay/paseo/pull/2) was rebased onto deviation 1 and merged through GitHub with a rebase merge.
Commit [`9fb6cb834`](https://github.com/kumekay/paseo/commit/9fb6cb83472470183b631a71ca7de49da61d5d0a) is the second commit above the release tag.

When the OpenAI STT language is `"auto"`, Paseo omits the language hint from the transcription request.
OpenAI then detects the spoken language.
Explicit languages and the default `en` are unchanged.
Local Parakeet is unchanged.

Set `features.dictation.stt.language` or `features.voiceMode.stt.language` to `"auto"`.
The dictation environment override is `PASEO_DICTATION_LANGUAGE=auto`.
The change does not alter the machine's configuration.

## Verification

The merged tree matches the locally tested integration tree.
The following checks passed:

- `npm ci`.
- `npm run format`, with no remaining tracked changes.
- `npm run build:server`.
- `npm run typecheck` across all workspaces.
- `npm run lint`.
- `npx vitest run src/server/speech/providers/openai/stt.test.ts --bail=1` from `packages/server`: 3 tests passed.

The first commit hook found stale workspace declarations.
Rebuilding the server dependency stack resolved the errors without source changes.
The final Git description is `v0.11.2-2-g9fb6cb834`.
