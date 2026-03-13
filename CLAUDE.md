# Claude Instructions

## Analyse Competitors

When I say "analyse competitors":

1. Visit each competitor website listed in `competitors.md`
2. Check their pricing page
3. Review their blog/changelog for recent updates
4. Fill out `analysis-template.md` for each competitor
5. Review any changes to their UX
6. Review https://mobbin.com for design changes for each competitor
7. Create a comparison table showing key differences
8. Save everything in a folder named with today's date (e.g. `2026-03-13/`)
9. Generate an `index.html` in the dated folder — a self-contained single-page web app with:
   - Sidebar navigation for each competitor plus the comparison table and emerging competitors
   - Summary highlight cards (valuation, key stat, big news) at the top of each competitor view
   - All analysis sections rendered from the markdown content
   - Clean, minimal design using marked.js (from CDN) to render markdown inline
   - Open the HTML file in the browser automatically when done

Use web search to find recent news about each competitor.

Also search the web for any emerging competitors offering fintech solutions for B2B and consumers.
