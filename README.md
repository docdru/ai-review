# ai-review

Automated AI review of pull requests with Mistral or Claude (Anthropic), as
a GitHub composite action. One implementation for all repositories; each repository
describes what matters to it in `.github/ai-review.toml`.

The review is posted as **one PR comment**, updated on every push. It is
advisory: not a required check, and its findings should be verified.

## Why

- **One reviewer for many repositories.** The review logic, its safety
  measures and its tests live in one place. A fix or improvement reaches every
  repository as a normal Dependabot PR that bumps the pinned version, so each
  upgrade is itself reviewed.
- **Specialized where it matters.** Each repository describes its project,
  its review checklist and its reference documents (spec, README, project
  rules) in a small config file. The rest is shared.
- **Comparable results.** Every finding carries the same P0–P3 severity, and
  the verdict follows from the findings, so reviews read the same way across
  repositories.
- **Safe by construction.** The action never checks out or runs PR code, its
  instructions come from the base branch, and text that tries to steer the
  review is reported instead of followed.
- **More than one reviewer, if you want.** Mistral and Claude can review the
  same PR side by side, each in its own comment. A reviewer is switched on by
  adding its API key as a secret; without a key it stays off.
- **No silent gaps.** Truncated context, missing documents and skipped PRs
  are stated in the comment; errors fail the run.

## What it does

1. Reads `.github/ai-review.toml` from the PR's **base** commit (`main`), so a
   PR can't rewrite its own review instructions. A config that is new in the
   PR (first setup) is taken from the PR, with a notice.
2. Gathers, at the PR's **head** commit and through the GitHub API as text
   only: the diff with one header per file, the full content of every changed
   file, the PR title and description, and the configured reference documents
   (spec, README, AGENTS.md, ...). Notebooks are sent as cell sources without
   outputs. Generated and binary files are listed by name only.
3. Optionally adds **related context**: unchanged files that help judge the
   change (see [Related context](#related-context)).
4. Sends it to the model (Mistral or Claude) and asks for findings per configured section, plus a
   built-in "Surprising changes" section.
5. Posts or updates the comment: findings sorted by severity, minor ones
   folded away, a verdict computed from the findings, context notices, the
   model, token usage and which related files were sent.

Nothing from the PR is checked out, installed, imported or executed. The
script uses only the Python standard library; nothing is installed.

## Severity scale

The same four levels everywhere. The model returns the level; the label
depends on the section.

| Level | Security sections | Other sections | Verdict |
|---|---|---|---|
| **P0** | Critical | Blocker: breaks a rule, security or data | 🔴 `request_changes` |
| **P1** | High | Bug: likely bug or spec/doc mismatch | 🟠 `comment` |
| **P2** | Medium | Maintainability | 🟢 `approve` |
| **P3** | Low | Minor, optional (folded in the comment) | 🟢 `approve` |

Style nits that linters cover are never reported.

**Evidence:** every finding about a file quotes the line it is about. The
quote is checked against the PR and shown under the finding, so a finding can
be verified at a glance. A P0 whose quote is missing or not found in the PR is
shown as P1 (marked "was P0"), so one invented finding can't block a PR.

## Setup in a repository

1. Add the repository secret of each reviewer you want
   (*Settings → Secrets and variables → Actions*): `MISTRAL_API_KEY` for
   Mistral, `ANTHROPIC_API_KEY` for Claude, or both.
2. Copy [`examples/ai-review.yml`](examples/ai-review.yml) to
   `.github/workflows/ai-review.yml` and pin `docdru/ai-review` to a release
   commit SHA. Keep the `github-actions` ecosystem in `dependabot.yml`, so
   upgrades arrive as PRs.
3. Copy [`examples/ai-review.toml`](examples/ai-review.toml) to
   `.github/ai-review.toml` and describe the project.

The example workflow runs one job per provider. A job whose key is not set
ends green with a notice ("the Claude review is off") and posts nothing, so the
same workflow file fits every repository.

Each provider's job has its own triggers and its own concurrency group. In the
example, Mistral reviews every push, while Claude, the costlier reviewer,
reviews only when a PR is opened or marked ready for review, when the label
`ai-review` is added, or when started by hand (*Actions → AI PR Review → Run
workflow*, with the PR number). A new push cancels a running review of the same
provider only, so it never cancels a Claude review. Change the `if:` of a job
to give its provider other triggers.

Runs for non-draft PRs from branches in the repository by authors with write
access; fork, bot and draft PRs are skipped. Mark a draft "Ready for review"
to trigger it.

### Action inputs

| Input | Default | |
|---|---|---|
| `provider` | `mistral` | `mistral` or `anthropic`: which reviewer this step runs |
| `mistral-api-key` | `""` | pass `${{ secrets.MISTRAL_API_KEY }}`; empty = Mistral review off |
| `anthropic-api-key` | `""` | pass `${{ secrets.ANTHROPIC_API_KEY }}`; empty = Claude review off |
| `github-token` | `${{ github.token }}` | needs `contents: read`, `pull-requests: write` |
| `config` | `.github/ai-review.toml` | path in the calling repository |
| `pr-number` | the triggering PR | set it for runs without a `pull_request` event, e.g. `workflow_dispatch` |

## Configuration

`.github/ai-review.toml` (see the [annotated example](examples/ai-review.toml)).
Unknown keys are errors, so typos fail loudly.

| Key | Default | Meaning |
|---|---|---|
| `project` | – (required) | what the repository is: "You are a senior reviewer for …" |
| `instructions` | `""` | extra rules, known tricky areas |
| `model` | `mistral-large-2512` | pinned Mistral model |
| `context_tokens` | known per model | context window; required for models the action doesn't know |
| `max_output_tokens` | `8192` | room for the reply |
| `[reviewers.anthropic]` | see below | Claude's `model`, `context_tokens`, `max_output_tokens`, `effort`, and its own size limits |
| `[reviewers.mistral]` | – | alternative to the three top-level keys above (not both) |
| `reference_docs` | `[]` | `{ path, role, required = true, max_chars = 100000 }` |
| `generated_files` / `generated_suffixes` | `[]` | not sent, only named |
| `extra_binary_suffixes` | `[]` | added to the built-in list |
| `max_files` | `50` | more changed (non-binary) files: the PR is skipped with a comment |
| `max_file_chars` | `150000` | per changed file |
| `chars_per_token` | `3.0` | sizes the context budget (1.5–4.5); lower it if the model reports an oversized request |
| `[[sections]]` | – (≥ 1) | `key`, `title`, `checklist`, `security = false`, `reference = false`, `labels` (4 strings) |
| `[related]` | off | `tests`, `imports`, `nearby` (each `false`), `max_chars = 200000`, `max_file_chars = 40000`, `max_files = 30`, `[[related.rules]]` with `when` and `send` |

### Reviewers (providers)

The top-level `model`, `context_tokens` and `max_output_tokens` are Mistral's.
Claude has its own table; without it, Claude's defaults apply:

```toml
[reviewers.anthropic]
model = "claude-opus-5-5"     # default; or "claude-fable-5-2", "claude-sonnet-5-5", ...
max_output_tokens = 32000     # default; thinking counts toward it
# effort = "high"             # low | medium | high | xhigh | max; omitted = model default
# context_tokens = 300000     # cap the budget below the 1M window to bound cost
# max_file_chars = 60000      # per changed file, for this reviewer only
# related.max_chars = 60000   # related context, for this reviewer only
```

A reviewer table may also set size limits for that reviewer only:
`max_file_chars` and `related.max_chars`, `related.max_file_chars`,
`related.max_files`. They replace the top-level values in that provider's run
and leave the other provider's run unchanged, so the costlier reviewer can get
a smaller context. Which related files are sent (`tests`, `imports`, `nearby`,
rules) stays shared.

The project, sections, reference docs and related context are shared: both
reviewers get the same prompt and the same checklist. Claude's reply is held to
the review's JSON schema (structured outputs). Each provider keeps its own
comment, headed "AI review (Mistral)" or "AI review (Claude)".

Cost: Claude models have a 1M-token window, so the budget allows ~2.9M
characters before anything is trimmed. Ordinary PRs are far below that; set
`context_tokens` lower to cap what a very large PR can send (200,000 caps the
prompt at about 140k tokens), lower `related.max_chars` in the same table, and
run Claude on fewer events (see the example workflow).

### Related context

By default the reviewer sees the PR and the reference docs, and nothing else of
the repository. It cannot know that a changed function has a caller that now
breaks, or that the test next to a changed file no longer matches. `[related]`
sends unchanged files along for that:

```toml
[related]
tests = true     # tests of the changed files, found by name
imports = true   # files that import the changed files, and files they import
nearby = true    # names of the files and folders next to the changed files

[[related.rules]]            # "when a path like this changes, also send ..."
when = ["src/api/"]          # a folder prefix, or a glob ("*.sql"; * also crosses folders)
send = ["src/api/contract.py"]
```

| | What is sent | Found how |
|---|---|---|
| `tests` | Up to 3 tests per changed file | By name, in the same folder or under a tests folder: `x.test.ts`, `x.spec.ts` (also `x.dom.test.tsx`), `test_x.py`, `x_test.go`, `XTest.kt` |
| `imports` | Files that import a changed file, and files it imports: one step, no further | JavaScript and TypeScript relative imports (`./x`, `./x.js` for `x.ts`, folder `index`); Python relative imports, and absolute modules that fit exactly one file. Package names and path aliases are not followed |
| `nearby` | File and folder names, no content | The folders of the changed files |
| rules | The files a rule names | A changed path matches `when` |

Order and room: files by rule first, then tests, then importing and imported
files taking turns, the closest first. Related files only use the room the PR
left free, at most `max_chars`, never more than `max_files`, each cut at
`max_file_chars` with a marker. They never push out the diff or the changed
files. Files that did not fit are named in the prompt, and the comment's last
line gives the account: `Related context: 2 tests, 3 of 9 importing files`.

The reviewer is told that these files are context, not part of the PR: it uses
them to judge the change and reports a finding against the changed line that
causes it.

For `tests`, `imports` and `nearby` the action downloads the repository at the
PR head once, as an archive, and reads it in memory. Nothing is written to
disk and nothing is run; links and files over 300 kB are only named. If the
download fails, the review runs without them and says so. Rules alone need no
download. Expect more input tokens per review: on a 30-file PR in a large
TypeScript repository, about 185k characters of related files on top of 380k.

### Context budget

The budget is derived from the model: `(context_tokens − max_output_tokens) ×
chars_per_token` characters, ≈ 743k for Mistral Large 3 and ≈ 2.9M for
Claude's 1M-token models. Real reviews measured
about 3.6 characters per token; the default of 3 leaves headroom for text that
tokenizes worse.

New files are sent once: the diff only names them, and their full content
follows with the other changed files. A changed reference doc is sent once too:
its patch in the diff, its full new version with the reference docs. Ordinary
PRs are far below the budget and see no truncation. Above it, changed files are trimmed first (spread
proportionally), then the diff; reference docs never. Every cut is marked for
the model and listed as a notice in the comment. PRs with more than
`max_files` non-binary files or a diff over 1.5M characters get a "review
skipped" comment instead, which also replaces an older, now stale review.

### Failures

Errors fail the run with an `::error::` annotation: a revoked or invalid API
key, missing permissions, an invalid config, a cut-off reply.
GitHub calls are retried on 429/5xx/network errors (2/4/8 s, honouring
`Retry-After`); the model API gets one retry on 429/5xx (Anthropic's 529
"overloaded" included), never after a timeout (the
request may already have been billed), and no retry that can't finish inside
the job's 15 minutes. An API key that is not set at all is not an error: it
means that reviewer is off.

## Try it locally

Builds the prompt and prints its size per part; calls nothing, posts nothing:

```sh
GITHUB_TOKEN=$(gh auth token) python3 ai_review.py --repo OWNER/REPO --pr 42 --dry-run
# test a config change before merging it, and look at the whole prompt:
GITHUB_TOKEN=$(gh auth token) python3 ai_review.py --repo OWNER/REPO --pr 42 \
    --dry-run --config path/to/ai-review.toml --dump /tmp/prompt.txt
# the budget and model of the Claude review:
GITHUB_TOKEN=$(gh auth token) python3 ai_review.py --repo OWNER/REPO --pr 42 --dry-run --provider anthropic
```

## Development

```sh
python3 -m unittest discover -s tests -v   # standard library, no network
ruff check . && ruff format --check . && mypy
```

Releases: bump `__version__` in `ai_review.py` and `pyproject.toml`, add a
`CHANGELOG.md` entry, merge, tag `vX.Y.Z`. Callers pin the tag's commit SHA.
