# Competitive Analysis — Claude Code Skill

A Claude Code project that automates fintech competitor research and generates a visual HTML report — all from a single slash command.

## What it does

Run `/analyse-competitors` in Claude Code and it will:

1. Visit each competitor's website, pricing page, and blog
2. Web search for recent news and product updates
3. Check Mobbin for design and UX changes
4. Search for emerging fintech competitors (B2B and consumer)
5. Save a full markdown analysis for each competitor
6. Generate a side-by-side comparison table
7. Build and open a self-contained HTML report — all in a dated folder

Everything is saved in a folder named with today's date (e.g. `2026-03-13/`).

## Setup

### 1. Install Claude Code
```bash
npm install -g @anthropic/claude-code
```

### 2. Clone this repo
```bash
git clone https://github.com/YOUR_USERNAME/competitive-analysis.git
cd competitive-analysis
```

### 3. Edit `competitors.md` with your own list
```markdown
# Competitors

1. Competitor Name - https://example.com
2. Another Competitor - https://example.com
```

### 4. Run Claude Code and use the skill
```bash
claude
```
Then type:
```
/analyse-competitors
```

That's it. Claude will research everything in parallel and open the HTML report when done.

## Files

| File | Purpose |
|---|---|
| `competitors.md` | Your list of competitors to analyse |
| `analysis-template.md` | The sections filled out for each competitor |
| `.claude/commands/analyse-competitors.md` | The slash command skill |
| `CLAUDE.md` | Project-level instructions for Claude |

## Output (generated, not committed)

Each run creates a `YYYY-MM-DD/` folder containing:
- One `.md` file per competitor
- `comparison-table.md` — side-by-side comparison
- `emerging-competitors.md` — new players to watch
- `index.html` — self-contained visual report (opens in browser automatically)

## Customisation

- **Change competitors:** Edit `competitors.md`
- **Add/remove sections:** Edit `analysis-template.md`
- **Modify the workflow:** Edit `.claude/commands/analyse-competitors.md`

## Requirements

- [Claude Code](https://github.com/anthropics/claude-code)
- An Anthropic API key
