# Where the old files went

The old products, skills, and notes are not in this checkout. Git still has
them. Do not copy them back here.

The last column of each table points to a snapshot. `<commit>^:<path>` means the
path as it was just before that commit, usually because the commit removed,
moved, or replaced it. Without `^`, the snapshot is that commit itself. A
snapshot shows what existed then. It does not mean the code is still supported.

## Products

| What | Active in 2026 | Snapshot |
| --- | --- | --- |
| Waygent: ran coding plans with several agents. Full tree with apps, packages, native code, tests, and docs | May–September | `44ec2256^:` |
| AgentLens: Python recorder and web viewer for agent runs, later replaced by Waygent's TypeScript Lens | May | `27bee96d^:components/agentlens/` |
| AgentLens at its first location | May | `58f49fee^:AgentLens/` |

AgentLens also has release tags:

| Tag | Commit |
| --- | --- |
| `agentlens-v0.1.0` | `5a337e1b` |
| `agentlens-v0.1.1` | `5abfd0fc` |
| `agentlens-v0.1.2` | `27f23e2c` |
| `agentlens-v0.1.3` | `0abc2a54` |

## Skills and executors

| What | Active in 2026 | Snapshot |
| --- | --- | --- |
| `korean-writing-editor` and `image-workbench` | August | `e25fd6d0^:skills/` |
| Last versions of the plan executors, plan runners, and Waygent skill | May–September | `feca2130^:skills/_legacy/` |
| Plan runner check and cutover scripts | July–September | `feca2130^:scripts/agent/` |
| All skills before the move to `_legacy` | May–August | `589550d5^:skills/` |
| Codex plan executor 3.1.0, before its harness was replaced | July | `5bccc240^:skills/kws-codex-plan-executor/` |
| `kws-spec-implementation-docs` | May–June | `19d96cf8^:skills/kws-spec-implementation-docs/` |
| AgentRunway: ran approved plans in isolated worktrees | May | `efd9ea83^:skills/agent-runway/` |
| KWS Agent Orchestrator, the earlier name of AgentRunway | May | `4f7d529f^:skills/kws-agent-orchestrator/` |
| First skill package, before it was cut down to the executors | May | `17ff6392^:ai/skills/` |
| First skill package with its session prompt skill | May | `dc0d0f9d^:ai/skills/` |

`korean-writing-editor` continues in the public
[beyondwin/skills](https://github.com/beyondwin/skills) repository.
`image-workbench` moved there too and was later retired.

## Notes, designs, and setup

| What | Active in 2026 | Snapshot |
| --- | --- | --- |
| Design history, incident reports, and migration plans | May–September | `c3dc2af7^:docs/` |
| Designs for both public skills and the `korean-writing-editor` evaluation | August | `e25fd6d0^:docs/` |
| Codex plan executor plans and designs | May–July | `e02d8a1d^:docs/` |
| AgentRunway and AgentLens designs, and early notes | May | `8d9b38a5^:docs/` |
| First document index and inbox | May | `17ff6392^:docs/` |
| `ai/` workspace: shell runtime and dotfiles | May | `6becd659^:ai/` |

## Read an old file

These commands only read history. Replace the snapshot with one from the tables:

```bash
git ls-tree -r --name-only '44ec2256^:'
git ls-tree -r --name-only 'feca2130^:skills/_legacy/'
git show '44ec2256^:README.md'
```

If a file is not in a listed snapshot, search for the commit that removed it.
Then read the file from just before that commit:

```bash
git log 98d30bf6 --no-renames --diff-filter=D --format='%h %ad %s' --date=short --name-only -- '*pricing-snapshot.json'
git show '5bccc240^:skills/kws-codex-plan-executor/data/pricing-snapshot.json'
```

## Why commits appear twice

Most commits before October 2026 exist twice. One copy lost its
`Co-authored-by` lines, and merge `082e6c74` joined both copies. Their files are
identical. This page uses the copy that ends at `98d30bf6`, which also holds the
tags. Start a search from that commit, as above, to avoid the second copy. Some
May 2026 commits still appear twice, because that copy has an older merge of the
same kind.

Keep both copies. Removing one means rewriting a published branch.

## If a snapshot is not found

The clone is probably shallow. Check it:

```bash
git rev-parse --is-shallow-repository
```

If the answer is `true`, fetch the rest of the history. This does not restore old
files into the checkout:

```bash
git fetch --unshallow --tags origin
```

Return to the [repository guide](README.md).
