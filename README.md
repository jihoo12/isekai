# Isekai — Guild Card Generator

Turn your GitHub profile into a fantasy adventurer card.

Enter a GitHub username and receive a parchment-styled RPG card with stats (STR, INT, VIT, LUK, CON), a language-based class, and a rank from **F** to **SS** — all derived from your public repositories, stars, followers, and contributions.

## Live Demo

Open `index.html` in a browser and summon your card.

## CLI Usage

Generate a standalone SVG card without a browser:

```bash
node generate-card.js <github-username>
```

Or set the environment variable:

```bash
GITHUB_USERNAME=jihoo node generate-card.js
```

Output defaults to `guild-card.svg`. Override with `OUTPUT_SVG=path/to/output.svg`.

Set `GH_TOKEN` for higher API rate limits.

## How Stats Are Calculated

| Stat | Source |
|------|--------|
| STR  | Stars earned × 1.5 |
| INT  | Public repos × 2 + languages × 5 |
| VIT  | Account age in years × 12 |
| LUK  | Followers × 1.2 |
| CON  | Total contributions × 0.05 |

## License

[Apache License 2.0](LICENSE)
