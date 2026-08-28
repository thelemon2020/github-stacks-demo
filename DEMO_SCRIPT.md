# Live demo script

Uses the official [`gh stack`](https://gh.io/stacks) extension
(`gh extension install github/gh-stack`). Run `gh stack checkout 4` (or any
PR/branch in it) to get the stack checked out locally before the talk.

Rehearse in [github-stacks-demo-practice](https://github.com/thelemon2020/github-stacks-demo-practice)
first — same script, own PR numbers, safe to merge/break.

## Cast

- **The stack** — [#1](../../pull/1) → [#2](../../pull/2) → [#3](../../pull/3)
  (`stack/1-kind-of-blue` → `stack/2-head-hunters` → `stack/3-love-supreme`),
  created with `gh stack submit` and linked as **stack #4** on GitHub. Each
  PR shows a real `1/3` / `2/3` / `3/3` badge and a "Stack created with
  GitHub Stacks CLI" note — this is the actual native feature, not just PRs
  pointed at each other's branches.
- **The traditional chain** — [#5](../../pull/5) → [#6](../../pull/6) → [#7](../../pull/7)
  (`trad/1-rumours` → `trad/2-dark-side` → `trad/3-abbey-road`), same shape,
  same content pattern, but created with plain `git checkout -b` + `gh pr
  create --base <branch>` — no `gh stack` involved. This is what "stacked
  PRs" looked like before the CLI/product feature existed, and it's still
  what you get if you build the chain by hand. Gets consumed in Beat 5, so
  it can't double as the retrofit demo — that's a separate pair.
- **The retrofit pair** — [#9](../../pull/9) → [#10](../../pull/10)
  (`retrofit/1-in-rainbows` → `retrofit/2-kid-a`), also plain branch-off-branch,
  also never touched by `gh stack` — until Beat 6, live.
- **The conflict demo** — [#8](../../pull/8) (`demo/conflict-blue-train`),
  based on `main`, edits the exact same line as #1.

## Beat 1 — Show the real stack

Open #1, #2, #3. Point out the `N/3` badge in the header and the "Stack
created with GitHub Stacks CLI" line — that's GitHub's own stack object
(#4), not an inference from matching base branches. Then open #6
(traditional chain) next to it: same "wants to merge into a branch" shape,
none of the stack UI, because it was never registered as one.

```bash
gh stack view          # ASCII view of the local stack
```

## Beat 2 — A fixup ripples up cleanly

```bash
gh stack checkout 1               # jump to the bottom layer
# edit RECORDS.md — tweak the Kind of Blue price
git commit -am "Fix Kind of Blue price"
gh stack submit --auto            # pushes + updates PR #1 in place
```

Flip to #2 and #3 — diffs untouched, nothing to rebase by hand.

## Beat 3 — Reorder the stack live

```bash
gh stack modify
```

Opens a TUI over the 3-layer stack. Reorder so `stack/3-love-supreme` (A
Love Supreme) comes *before* `stack/2-head-hunters` (Head Hunters), press
Ctrl+S. The TUI stages drop / fold / insert / reorder / rename operations
and applies them all together. Then:

```bash
gh stack submit --auto            # push the new order, update PRs #1-3
```

Refresh the PRs — the diffs and base chain now reflect the new order, no
manual cherry-picking or branch surgery.

## Beat 4 — Atomic stack merge, one command

```bash
gh stack merge --yes --merge      # merges the whole stack, all-or-nothing
```

The headline feature: one atomic operation merges every layer using a real
merge commit — if any layer can't merge, none do. (If the repo used a merge
queue, this would enqueue the stack instead of merging directly.)

## Beat 5 — Contrast: the traditional chain, by hand

Merge #5 (`trad/1-rumours`) with **"Squash and merge"** in the web UI.
Flip to #6: squash rewrites the commit into a new SHA, so even though
GitHub retargets #6's base to `main`, git no longer sees #6 as a
descendant of what's on `main` — it shows a conflict / polluted diff that
#2 never had. Fix it the manual way:

```bash
git fetch origin
git checkout trad/2-dark-side
git rebase origin/main
git push --force-with-lease
```

Repeat for #7, or just narrate it — this per-layer manual rebase is
exactly what `gh stack merge` collapsed into one command in Beat 4.

## Beat 6 — Retrofit an existing chain into a stack

#9 → #10 (`retrofit/1-in-rainbows` → `retrofit/2-kid-a`) were built with
plain branches — nobody used `gh stack` to make them. Turn them into a real
stack, live, with zero local setup:

```bash
gh stack link 9 10
```

Refresh #9 and #10 — they now carry the same `N/2` badge and stack object
as #1-3 did from the start. The point: you don't need buy-in on day one,
or even to be the person who created the PRs — any existing branch-off-branch
chain (jj, Sapling, git-town, or just raw git) can become a real GitHub
stack after the fact. Optionally follow with `gh stack merge --yes` to
merge it the atomic way too.

## Beat 7 — Resolve a real conflict on camera

Now that Kind of Blue is merged into `main`, open #8
(`demo/conflict-blue-train`) — it touches the same insertion point, so
GitHub shows a genuine merge conflict. Resolve it live in GitHub's web
conflict editor and merge.

## Punchline

Same content, same branch-off-branch shape everywhere. The traditional
chain needed a manual rebase dance after a squash-merge broke the link; the
`gh stack` chain merged atomically in one command, reordered itself with a
TUI instead of manual rebasing, and — as Beat 6 showed — didn't even need
to be built with `gh stack` in the first place. The win isn't the branch
topology. It's the tooling that understands the topology, whenever you
decide to point it at one.
