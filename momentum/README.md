# AI Tools Momentum Index

Which tools on the [Awesome AI Marketing](../README.md) list are gaining attention, and which are cooling off. Rebuilt automatically every Monday by [a GitHub Action](../.github/workflows/momentum.yml); nobody edits these numbers by hand.

**Last updated:** 14 December 2026

**This month's biggest mover:** Mailchimp (+125%). **Cooling off most:** Canva (-40%).

![Momentum chart](chart.svg)

| Rank | Tool | Momentum | Wikipedia views (28 days) | Change | HN mentions (28 days) | Change | GitHub stars | Stars gained (28 days) |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Mailchimp | **+125%** | 8,020 | +126% | 40 | +124% | – | – |
| 2 | Perplexity | **+60%** | 51,394 | -14% | 246 | +134% | – | – |
| 3 | Ahrefs † | **+26%** | – | – | 9 | +26% | – | – |
| 4 | CapCut | **+25%** | 33,396 | +43% | 3 | +8% | – | – |
| 5 | n8n | **+16%** | 9,953 | +3% | 63 | +29% | 214,151 | – |
| 6 | Grammarly | **+15%** | 15,543 | +59% | 10 | -30% | – | – |
| 7 | Streamlit † | **+10%** | – | – | 7 | +10% | 46,759 | – |
| 8 | Semrush | **+7%** | 3,415 | +6% | 4 | +7% | – | – |
| 9 | ElevenLabs | **+5%** | 30,893 | +8% | 43 | +3% | – | – |
| 10 | Claude | **+5%** | 199,772 | +8% | 7,739 | +3% | – | – |
| 11 | Listmonk † | **+0%** | – | – | 0 | +0% | 24,699 | – |
| 12 | Evidence † | **+0%** | – | – | 0 | +0% | 7,191 | – |
| 13 | Notion | **-0%** | 9,135 | -22% | 112 | +21% | – | – |
| 14 | Ghost | **-1%** | 1,347 | -3% | 1 | +0% | 56,040 | – |
| 15 | Vercel | **-3%** | 13,582 | -2% | 297 | -4% | – | – |
| 16 | Zapier | **-3%** | 3,192 | -9% | 13 | +3% | – | – |
| 17 | Umami † | **-4%** | – | – | 1 | -4% | 40,801 | – |
| 18 | GrowthBook † | **-4%** | – | – | 0 | -4% | 8,720 | – |
| 19 | Midjourney | **-4%** | 11,989 | -13% | 20 | +5% | – | – |
| 20 | Astro † | **-6%** | – | – | 6 | -6% | 64,676 | – |
| 21 | Gemini | **-6%** | 55,259 | -35% | 1,625 | +22% | – | – |
| 22 | HeyGen | **-7%** | 2,140 | -6% | 1 | -7% | – | – |
| 23 | Adobe Firefly | **-7%** | 1,927 | -10% | 2 | -4% | – | – |
| 24 | Runway | **-9%** | 3,367 | -19% | 1 | +0% | – | – |
| 25 | Descript † | **-13%** | – | – | 2 | -13% | – | – |
| 26 | Model Context Protocol | **-14%** | 33,797 | -4% | 6 | -24% | 92,867 | – |
| 27 | PostHog † | **-15%** | – | – | 28 | -15% | 41,554 | – |
| 28 | Google Analytics | **-16%** | 2,348 | -37% | 15 | +5% | – | – |
| 29 | Figma | **-24%** | 14,128 | -24% | 105 | -24% | – | – |
| 30 | ChatGPT | **-26%** | 1,179,325 | -56% | 1,450 | +5% | – | – |
| 31 | NotebookLM | **-36%** | 6,098 | -47% | 3 | -24% | – | – |
| 32 | Canva | **-40%** | 49,346 | -57% | 31 | -23% | – | – |

† One signal only (no Wikipedia article), so treat the score with more caution.

## How the score works

For each tool, every available signal compares the last 28 days with the 28 days before:

- **Wikipedia views**: daily page views of the tool's English Wikipedia article, excluding bots ([Wikimedia API](https://wikimedia.org/api/rest_v1/)).
- **Hacker News mentions**: stories and comments matching the tool's name ([HN Algolia API](https://hn.algolia.com/api)). A rough signal of builder interest.
- **GitHub stars**: shown for open-source tools as context, not scored. Stars gained appears once the index has 4 weeks of its own history.

Small numbers are damped (adding 500 views and 25 mentions to both windows) so a jump from 3 to 9 doesn't read as +200%. **Momentum** is the average change across the Wikipedia and Hacker News signals a tool has. It measures attention, not quality: a tool can trend because of bad news too.

Raw weekly numbers live in [data/history.csv](data/history.csv), so anyone can check or reuse them. The code is [momentum.py](momentum.py), standard-library Python with no keys.

## Run it yourself

```bash
python3 momentum/momentum.py
```

Add or change tools in [tools.json](tools.json).

## Data gaps this week

- Ahrefs: no wikipedia data for `Ahrefs`
