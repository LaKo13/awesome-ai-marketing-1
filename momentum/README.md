# AI Tools Momentum Index

Which tools on the [Awesome AI Marketing](../README.md) list are gaining attention, and which are cooling off. Rebuilt automatically every Monday by [a GitHub Action](../.github/workflows/momentum.yml); nobody edits these numbers by hand.

**Last updated:** 21 December 2026

**This month's biggest mover:** Grammarly (+38%). **Cooling off most:** Canva (-43%).

![Momentum chart](chart.svg)

| Rank | Tool | Momentum | Wikipedia views (28 days) | Change | HN mentions (28 days) | Change | GitHub stars | Stars gained (28 days) |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Grammarly | **+38%** | 19,303 | +101% | 11 | -25% | – | – |
| 2 | Ahrefs † | **+29%** | – | – | 11 | +29% | – | – |
| 3 | CapCut | **+26%** | 35,848 | +40% | 4 | +12% | – | – |
| 4 | Listmonk † | **+24%** | – | – | 6 | +24% | 24,784 | – |
| 5 | Streamlit † | **+14%** | – | – | 7 | +14% | 46,866 | – |
| 6 | n8n | **+14%** | 9,415 | -2% | 62 | +30% | 214,824 | – |
| 7 | Ghost | **+5%** | 1,324 | +2% | 2 | +8% | 56,070 | – |
| 8 | Midjourney | **+3%** | 11,885 | -10% | 19 | +16% | – | – |
| 9 | ElevenLabs | **+1%** | 30,841 | +6% | 40 | -3% | – | – |
| 10 | Evidence † | **+0%** | – | – | 0 | +0% | 7,212 | – |
| 11 | Zapier | **-1%** | 3,159 | -4% | 14 | +3% | – | – |
| 12 | Vercel | **-2%** | 13,257 | +1% | 291 | -6% | – | – |
| 13 | Semrush | **-3%** | 3,279 | +3% | 2 | -10% | – | – |
| 14 | Descript † | **-4%** | – | – | 2 | -4% | – | – |
| 15 | Umami † | **-4%** | – | – | 1 | -4% | 40,921 | – |
| 16 | GrowthBook † | **-4%** | – | – | 0 | -4% | 8,734 | – |
| 17 | Claude | **-5%** | 172,384 | -13% | 8,083 | +3% | – | – |
| 18 | Gemini | **-6%** | 50,350 | -31% | 1,908 | +20% | – | – |
| 19 | HeyGen | **-7%** | 2,106 | -6% | 1 | -7% | – | – |
| 20 | Adobe Firefly | **-9%** | 1,785 | -14% | 2 | -4% | – | – |
| 21 | Runway | **-10%** | 3,100 | -19% | 1 | +0% | – | – |
| 22 | Notion | **-11%** | 8,552 | -22% | 103 | +0% | – | – |
| 23 | Perplexity | **-14%** | 46,071 | -23% | 179 | -4% | – | – |
| 24 | PostHog † | **-14%** | – | – | 29 | -14% | 41,684 | – |
| 25 | Google Analytics | **-15%** | 2,192 | -33% | 13 | +3% | – | – |
| 26 | Model Context Protocol | **-18%** | 32,652 | -7% | 5 | -29% | 93,059 | – |
| 27 | ChatGPT | **-18%** | 1,096,486 | -48% | 1,594 | +12% | – | – |
| 28 | Figma | **-23%** | 12,802 | -27% | 121 | -18% | – | – |
| 29 | Astro † | **-24%** | – | – | 3 | -24% | 64,774 | – |
| 30 | NotebookLM | **-33%** | 5,355 | -46% | 4 | -19% | – | – |
| 31 | Mailchimp | **-38%** | 4,704 | -28% | 7 | -48% | – | – |
| 32 | Canva | **-43%** | 43,114 | -55% | 27 | -32% | – | – |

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
