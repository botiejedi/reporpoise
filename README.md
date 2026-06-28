# 🐬 reporpoise

**Reuse before rewrite.** Two Claude Code skills that make you check whether something already exists on GitHub *before* you build it — and then check whether it actually fits.

- **`/reporpoise`** — before planning a project or non-trivial feature, distills the idea and searches GitHub (via `gh`) for existing projects/libraries that already solve it. Returns a ranked shortlist with stars, recency, license, and an **Adopt / Fork / Reference / Reject** verdict.
- **`/reporpoise-review`** — once a candidate is on the table, reviews whether its design, architecture, license, maintenance, and extensibility actually fit *your* idea before you commit to building on it.

Both also trigger automatically when you start project/feature work, so you don't have to remember the command.

## Install

```
/plugin marketplace add botiejedi/reporpoise
/plugin install reporpoise@reporpoise
```

Then start a project, or run `/reporpoise` manually.

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated via `gh auth login` — recommended for repo/code search. Without it the skills fall back to web search.

## Pairs well with (optional)

- [`ponytail`](https://github.com/DietrichGebert/ponytail) — same "don't write code you don't need to" philosophy.
- `superpowers` — `reporpoise` slots between `brainstorming` and `writing-plans`.

## License

MIT
