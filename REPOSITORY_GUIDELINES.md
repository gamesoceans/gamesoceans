# Repository Guidelines

To maintain a professional ecosystem, all repositories within the `gamesoceans` organization must adhere to the following standards.

## 1. Naming Conventions
Repositories should have clean, lowercase names using hyphens (`-`).

- **Ecosystem Core:** `go-[project-name]` (e.g., `go-launcher`, `go-sdk`)
- **Websites:** `go-[site-purpose]` (e.g., `go-website`, `go-docs`)
- **Games:** `game-[title]` (e.g., `game-project-nova`)
- **Templates:** `template-[type]` (e.g., `template-unity-2d`)

## 2. Descriptions & Topics
Every repository **must** have:
1. A clear, one-sentence description ending with a period.
2. A URL pointing to the relevant documentation or live site.
3. Relevant GitHub topics (minimum 3, e.g., `gaming`, `open-source`, `unity`).

## 3. Standard Repository Structure
Every repository should contain the following files at the root:
- `README.md` (Using the official Games Oceans README template)
- `LICENSE` (Usually MIT for open-source tools, or proprietary for internal games)
- `.gitignore` (Specific to the tech stack)
- `CONTRIBUTING.md` (Link back to the main org contributing guide)

## 4. Branching Strategy
We use Trunk-Based Development or GitHub Flow.
- `main` or `master` is always deployable/stable.
- Feature branches should be named: `feat/[feature-name]` or `fix/[bug-name]`.
- All PRs require at least 1 approving review from a Core Maintainer before merging.
