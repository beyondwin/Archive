# Repository guide

People start at [README.md](../README.md). AI agents start at
[AGENTS.md](../AGENTS.md). Both point here.

## File roles

| File | Purpose |
| --- | --- |
| [README.md](../README.md) | Repository purpose and starting points |
| [AGENTS.md](../AGENTS.md) | Shared rules for AI agents |
| [history.md](history.md) | Index of old products, skills, and notes in Git history |
| [CLAUDE.md](../CLAUDE.md), [GEMINI.md](../GEMINI.md), [Copilot](../.github/copilot-instructions.md) | Tool entry points that link to the shared rules |
| [.gitignore](../.gitignore) | Excludes secrets and local tool state |
| [archive.yml](../.github/workflows/archive.yml) | Checks the archive boundary, local file links, and history index |

Cursor reads the root [AGENTS.md](../AGENTS.md) directly, so no separate
`.cursor/rules/` file is needed. See the [Cursor rules documentation](https://cursor.com/docs/rules).

Keep this layout small. Historical material belongs in Git history; use
[history.md](history.md) to make it discoverable instead of restoring it here.
There are no product dependencies, build steps, or application tests.

## Archive check

GitHub Actions runs the check on every push and pull request. The workflow
contains its full implementation; no project package or separate checker is
needed.

- Only the files listed in the workflow may be tracked, and all must exist as
  regular, non-executable files. This also rejects product code, symlinks,
  submodules, and accidentally tracked local state.
- Local inline links in tracked `.md` files must point to tracked
  files inside this repository. Ignored and untracked files cannot satisfy a
  link, and local tool notes are not scanned.
- Use inline links with relative file paths. Keep each link on one line and
  without a title. External HTTP(S) URLs, email
  links, heading anchors, reference-style links, and code examples are not
  validated by this file-link check.
- Every table row in [history.md](history.md) must match one of its two table
  headers and end with a commit reference that exists in the current branch. Each listed tag must still point
  to its listed commit.

The history check proves that a reference opens. It does not prove that the
description is right, and it cannot stop a force push or a deleted tag.

## Add a history entry

When a change removes something worth finding later, add a row to
[history.md](history.md) in the same change. A commit cannot contain its own
hash, so use the commit before the removal: run `git rev-parse --short=8 HEAD`
before committing, and write `<commit>:<path>` without `^`. That commit must
reach `main`, so do not squash or rebase the branch afterwards.

When adding or moving an archive file, update the workflow's allowed file
list and the relevant links in the same change. Keep shared rules in
[AGENTS.md](../AGENTS.md) and use the tool entry points only to link there.
Review `git status --short --untracked-files=all` and `git diff --check` before
committing. The GitHub check validates the committed tree, not ignored local
folders.
