# github-stacks-demo

A throwaway repo built to demo GitHub stacked PRs live in a lightning talk,
using the official [`gh stack`](https://gh.io/stacks) CLI extension. Content
(a record store's new-arrivals sheet) is deliberately trivial — the point is
the PR/branch tooling, not the code.

```bash
gh extension install github/gh-stack
```

See [DEMO_SCRIPT.md](DEMO_SCRIPT.md) for the full walkthrough.

A separate [github-stacks-demo-practice](https://github.com/thelemon2020/github-stacks-demo-practice)
repo exists for rehearsal — same content and structure, safe to merge/break
freely without touching this one.

Open PRs:

- Real stack (via `gh stack`, tracked as stack #4): #1 → #2 → #3
- Traditional chain (plain branch-off-branch, squash-merged to show the break): #5 → #6 → #7
- Retrofit pair (plain branch-off-branch, linked into a stack live via `gh stack link`): #9 → #10
- Conflict demo: #8
