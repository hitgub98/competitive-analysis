Run a full competitive analysis using the competitors listed in `competitors.md`. Today's date is available in your context. Follow these steps:

## Setup
- Read `competitors.md` to get the list of competitor names and URLs
- Read `analysis-template.md` to understand the required sections
- Create a folder named with today's date (e.g. `2026-03-13/`) to store all output

## Research (run in parallel for speed)
For each competitor, launch a background research agent that:
1. Visits the competitor's homepage — captures current tagline, positioning, and marketing message
2. Visits their pricing page — captures all tiers, fees, and any recent changes
3. Visits their blog or changelog — lists the 5 most recent posts with dates
4. Web searches for "[Competitor] news [current year]" and "[Competitor] new features [current year]"
5. Web searches for "[Competitor] site:mobbin.com" — notes any design/UX findings
6. Notes observable UX and design changes on the website

Also launch a separate background agent to:
- Web search for emerging fintech competitors offering B2B and consumer solutions in the current year
- Return the top 8–10 with name, website, offering type (B2B/consumer/both), key differentiator, and funding/traction

## Output files
Save one markdown file per competitor in the dated folder, using the sections from `analysis-template.md`:
- Product Name
- Pricing Changes (since last review)
- New Features Announced
- Marketing Message Changes
- Notable Updates
- Look and Feel
- Enhancements to Design
- User Experience
- Notable News About Competitor

Also save:
- `emerging-competitors.md` — the emerging competitors findings
- `comparison-table.md` — a side-by-side markdown table covering: primary market, valuation, pricing model, free tier, key product features (personal banking, cards, lending, crypto, AI features, yield/savings), recent strategic moves, AI strategy, design aesthetic, Mobbin presence, banking licence status

## HTML report
Once all markdown files are written, generate a self-contained `index.html` in the dated folder with:
- A fixed sidebar with navigation buttons for each competitor, plus Comparison and Emerging sections
- Summary highlight cards at the top of each competitor view (e.g. valuation, big news, key metric)
- All markdown content rendered inline using marked.js from CDN (embed content as JS template literals — do not use fetch(), as file:// URLs will block due to CORS)
- Clean, minimal design: white surface, subtle borders, purple accent colour, responsive tables, hover states on table rows
- Automatically open the HTML file in the browser when complete (use `open index.html` on macOS)

## Done
Confirm all files saved and the browser has been opened.
