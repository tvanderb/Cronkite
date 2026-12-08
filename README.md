# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 8, 2026](reports/2026-12-08.md)**

*Last updated: 2026-12-08 22:18 UTC · Generated daily at 6:05 AM EST*

```
**Legible News — December 8, 2026**

### Armed conflicts and attacks
• Houthi rebels launch drone strikes on Riyadh’s Al Faisaliah Tower and a power plant on Saudi Arabia’s Farasan Islands, escalating regional tensions. ([The Guardian](https://www.theguardian.com/world/2026/dec/07/houthis-drone-strike-al-faisaliah-tower-riyadh-farasan-island-power-plant-saudi-arabia))
• Ukrainian President Volodymyr Zelenskyy urges the United States to maintain troop levels in Europe following reports of a potential Trump administration withdrawal. ([The Guardian](https://www.theguardian.com/world/2026/dec/08/zelenskyy-us-troops-europe-trump-withdrawal-threat-ukraine-russia))
• Fourteen U.S. Navy sailors died by suicide during the Iran conflict, prompting scrutiny of military mental-health management. ([The Guardian](https://www.theguardian.com/us-news/2026/dec/08/iran-war-navy-suicides))
• Gangs destroy a historic hotel in Port-au-Prince; the manager weighs whether to rebuild amid Haiti’s deepening security crisis. ([ABC News](https://abcnews.com/International/wireStory/manager-famed-haiti-hotel-gangs-destroyed-ponders-future-138764341))
• NYPD deploys 100 additional officers to patrol the subway system after the fatal stabbing of a chef; no hate-crime evidence found. ([The Guardian](https://www.theguardian.com/us-news/2026/dec/08/new-york-chef-subway-killing-no-hate-crime-evidence))
• Woolworths refunds online customers after a second cyber-attack this month disrupts operations across Australia. ([The Guardian](https://www.theguardian.com/business/2026/dec/09/woolworths-customers-refunded-for-online-orders-amid-second-cyber-attack-this-month))
• Decades of fires, leaks, power cuts and rodent infestations continue to delay the restoration of the Palace of Westminster. ([The Guardian](https://www.theguardian.com/uk-news/2026/dec/08/fires-leaks-power-cuts-mice-westminster-awaits-revamp))

### Politics and elections
• Far-right AfD politician Ulrich Siegmund elected premier of Saxony-Anhalt, the first far-right state leader in Germany since 1945. ([The Guardian](https://www.theguardian.com/world/2026/dec/08/far-right-afd-ulrich-siegmund-elected-germany-saxony-anhalt), [NPR](https://www.npr.org/2026/12/08/g-s1-158050/germany-far-right-party), [La Repubblica](https://www.repubblica.it/esteri/2026/12/08/news/sassonia-anhalt_voto_afd_siegmund_eletto_governatore-425779866/))
• Alexandria Ocasio-Cortez gains endorsements from prominent Democrats for a potential 2028 Senate run in New York. ([The Guardian](https://www.theguardian.com/us-news/live/2026/dec/08/donald-trump-supreme-court-arizona-voter-restrictions-government-shutdowns-iran-latest-news-updates))
• Israeli former chief of staff Gadi Eisenkot negotiates a coalition deal with an ultra-Orthodox party to secure a “Jewish majority” in the Knesset. ([The Guardian](https://www.theguardian.com/world/2026/dec/08/gadi-eisenkot-draft-deal-ultra-orthodox-party-israel))
• Canadian Prime Minister Mark Carney’s Liberals lose a Toronto seat in byelections, with climate policy cited as a key factor. ([The Guardian](https://www.theguard
```

Browse all past reports in the [`reports/`](reports/) directory.


## 📋 Table of Contents

- [Latest Report](#-📰-latest-report)
- [Quick Start](#-quick-start)
- [Features](#-features)
- [Sources](#-sources)
- [Configuration](#-configuration)
- [Automation](#-automation)
- [Documentation](#-documentation)

## 🚀 Quick Start

```bash
git clone https://github.com/tvanderb/Cronkite.git
cd news-aggregator
pip install -r requirements.txt
cp config.example.json config.json
# Edit config.json with your API keys
python cronkite.py
```

## ✨ Features

- **Multi-source aggregation** (RSS, social media, APIs)
- **Quality filtering** with source reputation scoring
- **Geographic diversity** analysis
- **Automated daily reports** via GitHub Actions
- **Comprehensive logging** system

## 🗂️ Sources

### Major News Outlets (RSS)
- BBC World — https://feeds.bbci.co.uk/news/world/rss.xml
- Guardian World — https://www.theguardian.com/world/rss
- CNN World — http://rss.cnn.com/rss/edition.rss
- ABC News — https://abcnews.go.com/abcnews/internationalheadlines
- NPR World — https://feeds.npr.org/1004/rss.xml
- Al Jazeera — https://www.aljazeera.com/xml/rss/all.xml
- Le Monde — https://www.lemonde.fr/rss/une.xml
- Der Spiegel — https://www.spiegel.de/international/index.rss
- La Repubblica — https://www.repubblica.it/rss/homepage/rss2.0.xml
- The Economist — https://www.economist.com/international/rss.xml
- Financial Times — https://www.ft.com/world?format=rss
- Nature — https://www.nature.com/nature.rss
- Science — https://www.science.org/rss/news_current.xml
- The Atlantic — https://www.theatlantic.com/feed/all/
- New Yorker — https://www.newyorker.com/feed/everything
- Bloomberg — https://feeds.bloomberg.com/politics/news.rss
- Vice News — https://www.vice.com/en/rss
- Vox — https://www.vox.com/rss/index.xml

### NewsAPI Sources (via https://newsapi.org/)
- Reuters
- Associated Press
- BBC News
- CNN
- The New York Times
- The Washington Post
- NPR
- USA Today
- Los Angeles Times
- The Wall Street Journal
- Bloomberg
- Politico
- The Atlantic
- The Economist
- Financial Times
- Science

### Social Media Sources
- Reddit r/news
- Reddit r/worldnews
- Reddit r/inthenews
- Reddit r/politics
- Reddit r/worldpolitics
- Reddit r/europe
- Reddit r/uknews
- Reddit r/usanews
- Reddit r/science
- Reddit r/technology
- Reddit r/environment
- Reddit r/business
- Hacker News
- Mastodon (mastodon.social)

### Government & Major Feeds
- NASA — https://www.nasa.gov/feed/
- GOV.UK News (UK) — https://www.gov.uk/search/news-and-communications.atom
- EU Newsroom — https://ec.europa.eu/commission/presscorner/api/rss?language=en
- United Nations News — https://news.un.org/feed/subscribe/en/news/all/rss.xml

### Academic & Research Feeds
- Harvard Gazette — https://news.harvard.edu/gazette/feed/
- MIT News — https://news.mit.edu/rss/feed
- UC Berkeley News — https://news.berkeley.edu/feed/
- University of Michigan News — https://news.umich.edu/feed/
- Johns Hopkins News — https://hub.jhu.edu/feed/
- University of Washington News — https://www.washington.edu/news/feed/
- University of British Columbia News — https://news.ubc.ca/feed/
- University of Manchester News — https://www.manchester.ac.uk/discover/news/feed/
- Nature News — https://www.nature.com/nature.rss
- Science News — https://www.science.org/rss/news_current.xml
- The Lancet — https://www.thelancet.com/rssfeed/lancet_current.xml
- Proceedings of the National Academy of Sciences — https://www.pnas.org/rss/current.xml
- PLOS One — https://journals.plos.org/plosone/feed/atom
- arXiv — https://export.arxiv.org/api/query?search_query=cat:cs.AI&sortBy=submittedDate&sortOrder=descending&max_results=25
- bioRxiv — https://connect.biorxiv.org/biorxiv_xml.php?subject=all

### Industry Feeds
- TechCrunch — https://techcrunch.com/feed/
- Wired — https://www.wired.com/feed/rss
- Ars Technica — https://feeds.arstechnica.com/arstechnica/index
- The Verge — https://www.theverge.com/rss/index.xml
- Engadget — https://www.engadget.com/rss.xml
- Forbes Innovation — https://www.forbes.com/innovation/feed/
- Fortune — https://fortune.com/feed/
- Business Insider — https://www.businessinsider.com/rss
- CNBC — https://www.cnbc.com/id/100003114/device/rss/rss.html
- MarketWatch — https://feeds.marketwatch.com/marketwatch/topstories/

## ⚙️ Configuration

Required API keys:
- [OpenRouter Cypher](https://openrouter.ai/) - Report generation
- [NewsAPI](https://newsapi.org/) - Additional news sources

```json
{
  "cypher_api_key": "your_key",
  "newsapi_key": "your_key",
  "hours_back": 24,
  "story_limit": 150
}
```

## 🤖 Automation

GitHub Actions automatically generate daily reports:
- **Schedule**: 6:05 AM EST daily
- **Output**: Downloadable news report artifact
- **Setup**: See [GitHub Actions Setup](GITHUB_ACTIONS_SETUP.md)

## 📚 Documentation

- [Logging System](LOGGING.md) - Logging configuration and usage
- [GitHub Actions Setup](GITHUB_ACTIONS_SETUP.md) - Automated workflow setup
- [Configuration Guide](config.example.json) - Example configuration
