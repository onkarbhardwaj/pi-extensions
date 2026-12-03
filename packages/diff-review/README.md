# Diff-review

Interactive local diff review for Pi. Find a checked-out branch across known repositories,
inspect its committed and working changes, select code ranges, and attach comments.

## Load

From this repository, use `pi -e ./packages/diff-review` for one run or
`pi install ./packages/diff-review` for a persistent local installation.

Requires Git and Pi's interactive terminal mode.

## Configure

Create `~/.pi/agent/diff-review/config.json` using
[`config.example.json`](config.example.json). A custom Pi agent directory changes
this location accordingly. Replace the neutral repository placeholder with an
existing local checkout and a valid base ref:

```json
{
  "version": 1,
  "ticketPrefixes": [],
  "repositories": [
    {
      "name": "my-project",
      "path": "~/workspaces/my-project",
      "defaultBase": "origin/main"
    }
  ]
}
```

Each repository needs a name, local path, and default base. The extension inspects
its Git worktrees; it does not clone repositories or fetch missing refs.
Config is read when you open a review, so changes apply on the next `/d` command.
Missing or invalid config produces an error notification.

An empty `ticketPrefixes` list uses case-sensitive literal branch-substring matching.
Set—for example—`["PROJ", "OPS"]` to match recognized ticket IDs case-insensitively
and exactly: `PROJ-12` must not select `PROJ-123`. Keys use letters, digits, or
underscores, starting with a letter, without the hyphen. The field may be omitted
and defaults to an empty list.

A full branch name always selects that branch, even when its ticket ID also matches
branches in other worktrees.

Ask Pi: “Read diff-review's README and config example. Ask me which local repositories,
base refs, and optional ticket prefixes to use, then help create my configuration.”

## Review

```text
/d feature-name
/d feature-name --base origin/main
/d PROJ-123
```

A match must identify exactly one checked-out branch. Ambiguous matches are reported
rather than picking an arbitrary worktree.

### Stacked branches

Base selection uses this order: explicit `--base`, immediate lower branch in a locally tracked gh-stack stack (or trunk for its bottom layer), then the exact branch's open GitHub PR base, then the repository's configured default. The header and output `baseSource` identify `explicit`, `stack-parent`, `stack-trunk`, `github-pr`, or `configured-default`. GitHub-derived bases use locally available `origin/<baseRefName>` and record `basePR`. The lookup is a read-only `gh pr list` request with a 15-second timeout; forks with the same head name are excluded. No matching PR uses the default. A failed lookup also uses the default, with a warning and `baseResolutionNote`; ambiguous PRs or missing PR base refs remain errors. No fetch is performed.

The extension reads gh-stack v0.2.0's schema-1 catalog from the common Git directory, including when the target is a linked worktree. It does not run `gh stack view --json`, because that command can refresh PR metadata, save state, and migrate legacy catalogs. No gh-stack installation or network access is required to read an existing catalog. Malformed, unsupported, ambiguous, legacy worktree catalogs, or missing local parent refs produce errors; `--base` bypasses stack lookup. Stacks without local tracking can resolve through their GitHub PR base.

Only the lower branch's committed history is used, not its working files. Merge-base comparison isolates the upper layer even if the parent advanced before a rebase. The catalog format is version-specific; future schema changes require an adapter update rather than silent guessing.

The snapshot compares the merge base with the working tree, including staged,
unstaged, and untracked non-ignored files. It requires resolved merge conflicts.
Binary, oversized, non-UTF-8, and unsupported Git entries are shown without selectable
code. The snapshot is not refreshed automatically; reopen the review after edits.

- Left/right arrows choose a file; up/down choose a line.
- Shift+up/down or Shift+click extends a selection.
- Tab/Enter choose controls. Comments can be edited or deleted.
- Mouse wheel scrolls; drag the divider or use `[` / `]` to resize the file list.
- **Ready** requires at least one comment and appends review JSON to the Pi editor.
- **Cancel** or Escape leaves the draft unchanged.

Ready does not submit a prompt, post a GitHub review, edit files, or run a model.
Review output includes excerpts, comments, worktree metadata, and content-hash prefixes;
inspect it before sending, particularly when reviewing private code.

If pipill is also loaded, its `(d)` button can open a review using the pill label.

Press `?` or click **[?] Help** for the full viewer controls. The normal footer shows only selection, comment and close hints. Help is scrollable with up/down arrows; Esc dismisses it without closing the viewer. During comment entry, only Enter/Esc hints are shown, and `?` remains ordinary input.

## Search within the viewed file

Click the top-right Search field or press `/` while viewing. The focused field has a highlighted background, accent label and text cursor. Type a literal, case-insensitive query; left/right arrows edit the query and up/down arrows move through matches with wraparound. The counter and arrows appear beside the field while searching. Enter or Esc clears the query, highlights and count, returning to viewing at the current scroll position without closing the modal.

Search covers the captured diff, including added and removed text, not line-number prefixes or saved comments. Counts remain stable when code lines wrap. Switching files leaves search mode; a new search applies to the newly selected file. Search navigation does not change the annotation selection. While entering a comment, `/`, `n` and `p` are ordinary input.

## Test

From this package: `npm test`. From the repository root: `npm test`.
