<h1 align="center">zenn</h1>

<p align="center">
  <strong>Technical articles and books published on Zenn.</strong><br>
  Managed with Zenn CLI, Bun, markdownlint, textlint, and Lefthook.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Zenn-3EA8FF.svg" alt="Platform: Zenn">
  <img src="https://img.shields.io/badge/runtime-Bun-fbf0df.svg" alt="Runtime: Bun">
</p>

---

This repository stores Markdown source files for technical articles and books published via [Zenn](https://zenn.dev/), complete with automated Japanese technical writing and Markdown linting.

## Features

- **Local preview & scaffolding** — Create and preview articles locally with [`zenn-cli`](https://zenn.dev/zenn/articles/zenn-cli-guide).
- **Automated prose & Markdown linting** — Checks articles with `markdownlint-cli2` and `textlint` (`textlint-rule-preset-ja-technical-writing`).
- **Git hooks** — Pre-commit checks managed with `lefthook`.

## Project Structure

| Directory | Description |
| --- | --- |
| `articles/` | Zenn article Markdown files |
| `books/` | Zenn book chapters and configs |
| `images/` | Local image assets referenced by articles and books |

## Getting Started

### Prerequisites

- **[Bun](https://bun.sh/)**

### Install dependencies

```sh
git clone https://github.com/caffelatte23/zenn.git
cd zenn
bun install
```

### Usage

```sh
bun run preview      # Start local Zenn preview server
bun run new          # Scaffold a new article in articles/
```

### Linting & Formatting

```sh
bun run lint:md      # Lint Markdown syntax (markdownlint-cli2)
bun run lint:text    # Lint Japanese technical prose (textlint)
bun run format:md    # Auto-fix Markdown lint issues
bun run format:text  # Auto-fix textlint issues
```

## Resources

- [Zenn CLI Guide](https://zenn.dev/zenn/articles/zenn-cli-guide)
