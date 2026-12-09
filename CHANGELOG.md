# Changelog

## 1.4.0 – 2026-12-09

- **Size limits per reviewer.** `[reviewers.<provider>]` may now set
  `max_file_chars` and `related.max_chars`, `related.max_file_chars`,
  `related.max_files`. They replace the top-level values in that provider's
  run only, so the costlier reviewer can get a smaller context while the
  other keeps the shared one. Together with `context_tokens` in the same
  table this bounds what one Claude review can cost.
- **`pr-number` input.** The PR to review; defaults to the triggering
  `pull_request` event's PR. Set it for reviews started another way, such as
  `workflow_dispatch`.
- **Example workflow: one job per provider, each with its own triggers.**
  Mistral reviews every push; Claude reviews when a PR is opened or marked
  ready, when the label `ai-review` is added, or when started by hand. Each
  job has its own concurrency group, so a push cancels a stale review of the
  same provider and never a running Claude review. Existing workflows keep
  working unchanged.

## 1.3.1 – 2026-12-04

- **Fix: Claude review failed with 400 on configs with five or more
  sections.** Anthropic's structured outputs allow at most 24 optional
  properties per request, and each section's finding had five optional fields
  (`file`, `line`, `quote`, `reference`, `suggestion`), so five sections plus
  "Surprising changes" sent 30. All finding fields are now required in the
  schema; Claude leaves a field that does not apply empty (`""` or `0`), which
  the comment treats as missing. Mistral is unchanged.

## 1.3.0 – 2026-12-01

- **Claude as a second reviewer (`provider: anthropic`).** The action now
  reviews with Mistral or with Claude through the Anthropic Messages API. Both
  get the same prompt, sections and context; Claude's reply is held to the
  review's JSON schema (structured outputs). Known Claude models
  (`claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`,
  `claude-haiku-5-5`) get their 1M-token budget automatically.
- **Configured per provider.** `[reviewers.anthropic]` sets Claude's `model`
  (default `claude-opus-5-5`), `max_output_tokens` (default 32,000; thinking
  counts toward it), `effort` and `context_tokens`. Mistral keeps the
  top-level keys, or `[reviewers.mistral]` instead. Unknown keys in any
  reviewer table are errors in every run.
- **A reviewer runs only where its key is set.** `mistral-api-key` is no
  longer required. If the selected provider's key is empty, the run ends green
  with a notice and posts nothing. The example workflow runs one matrix job
  per provider, so a repository switches a reviewer on by adding its secret.
  **Change:** a missing `MISTRAL_API_KEY` used to fail the run; it now skips
  the Mistral review. A revoked or invalid key still fails.
- **One comment per provider.** Claude's comment has its own marker; the
  Mistral comment keeps the 1.x marker, so existing comments are still
  updated. Headings now name the provider: "AI review (Mistral)",
  "AI review (Claude)".
- Anthropic's 529 "overloaded" is retried once like other 5xx; a cut-off
  (`max_tokens`, context window) or refused reply fails with a clear error.
- `--provider` for local dry runs.

## 1.2.0 – 2026-11-20

- **Related context (`[related]`, off by default).** Until now the reviewer saw
  the diff, the changed files and the reference docs, and nothing else of the
  repository: not the callers of a changed function, not the test next to a
  changed file. Four additions, each switched on in the config:
  - `tests = true`: the tests that belong to a changed file by name
    (`x.test.ts`, `x.spec.ts`, `test_x.py`, `x_test.go`, `XTest.kt`).
  - `imports = true`: one step along the imports, in both directions: files
    that import a changed file and files it imports. JavaScript, TypeScript and
    Python; relative imports, and absolute Python modules that fit one file.
  - `nearby = true`: the names of the files and folders next to the changed
    files, so the reviewer knows what exists.
  - `[[related.rules]]`: "when a path like this changes, also send these
    files", for contracts and interfaces a change must honour.
- Related files only use room the PR left free (at most `related.max_chars`,
  200,000 by default), never push out the diff or the changed files, and are
  capped per file and in number. What did not fit is named in the prompt.
- The comment's last line says what was sent ("Related context: 2 tests,
  3 of 9 importing files"), and `--dry-run` shows the part and its size.
- For tests, imports and nearby names the repository is downloaded once as an
  archive and read in memory: nothing is written to disk, nothing is run,
  links are ignored. Memory is bounded: no response is buffered beyond
  150 MB, a file over 300 kB is only named, and reading stops at 200 MB of
  text (with a notice). A related file that is too large to read is counted
  and named like one that did not fit. If the download fails, the review still
  runs, with a notice. Rules alone need no download.
- Without a `[related]` table nothing changes: same prompt, same API calls.

## 1.1.0 – 2026-11-06

- **Evidence for findings.** Every finding about a file carries a `quote`: one
  line copied from the diff or the file. The script checks it against the
  context the model saw (whitespace-insensitive, diff markers ignored) and
  shows it under the finding. A **P0 whose quote is missing or not found is
  shown as P1**, so a single invented finding can no longer turn the verdict
  into `request_changes`.
- Prompt: re-read the quoted line before reporting and drop findings the code
  already handles; cite only what the context contains (no invented URLs or
  document sections); a P0 security finding must name how it can be exploited.
- **More room for large PRs.** New files are sent once: the diff only names
  them, since their full content is sent anyway (it used to be sent twice, as
  an all-"+" patch and as the file). The budget assumes 3 characters per token
  instead of 2, based on ~3.6 measured in real reviews: ≈ 743k instead of
  ≈ 496k characters for Mistral Large 3. Configurable as `chars_per_token`.
- Binary files no longer count toward `max_files`.
- **A changed reference doc is sent once.** When a PR changes a reference doc
  (say the spec), its full new version was sent twice: as a reference doc and
  again as a changed file, where it competed with the code for room and was
  the first thing trimmed. Now the diff keeps its patch, and the changed-files
  list points to the reference copy. A doc longer than its `max_chars` still
  keeps its full copy as a changed file. On kidsmedia this saves ~95–115k
  characters on every PR that touches its 114k-character spec.

## 1.0.0 – 2026-11-05

First release.

- Composite action; repository-specific prompt, sections, reference docs and
  file lists in `.github/ai-review.toml`, read from the PR's base commit.
- One severity scale P0–P3 on every finding, with per-section labels
  (Critical/High/Medium/Low for security). The verdict is computed from the
  findings; minor findings are folded.
- Context budget derived from the model's context window.
- Oversized PRs get a "review skipped" comment, which replaces an older review.
- Retries for GitHub and Mistral with a job deadline; Mistral timeouts are
  never retried; `length` and `model_length` cut-offs are detected.
- Notices for unreadable changed files and large files without a patch.
- Notebooks reviewed as cell sources; token usage shown in the comment.
