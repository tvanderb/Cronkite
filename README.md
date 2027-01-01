# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[January 1, 2027](reports/2027-01-01.md)**

*Last updated: 2027-01-01 18:48 UTC · Generated daily at 6:05 AM EST*

```
**January 1, 2027**

**Armed conflicts and attacks**
• Israeli strikes in Gaza kill at least 18 Palestinians as conflict continues into the new year ([Guardian](https://www.theguardian.com/world/2027/jan/01/israel-gaza-strikes-west-bank))
• Ukraine enters 2027 with power outages and ongoing threat of attacks as New Year's ceasefire ends; separate reports indicate the truce generally held despite mutual accusations of violations ([Guardian](https://www.theguardian.com/world/2026/dec/31/ukraine-new-year-power-outages-threat-attacks-ceasefire-ends), [Le Monde](https://www.lemonde.fr/international/live/2027/01/01/en-direct-guerre-en-ukraine-la-treve-du-nouvel-an-semble-globalement-tenir-malgre-des-accusations-reciproques-de-violer-le-cessez-le-feu_6825724_3210.html))
• DR Congo agrees to a one-month humanitarian ceasefire with rebel groups ([Guardian](https://www.theguardian.com/world/2027/jan/01/dr-congo-ceasefire-rebel-groups))
• Iran warns it is prepared for renewed war, per year-end assessment ([Bloomberg](https://www.bloomberg.com/news/videos/2026-12-31/balance-of-power-12-31-2026-video))
• Cuba accuses the U.S. of bombing Havana facilities manufacturing "defensive drones," escalating bilateral tensions ([Le Monde](https://www.lemonde.fr/international/article/2027/01/01/cuba-indique-que-plusieurs-dizaines-de-drones-defensifs-etaient-fabriques-dans-les-installations-bombardees-par-les-etats-unis-a-la-havane_6827328_3210.html))
• Trump raises tariffs on Canadian vehicles and auto parts to 35%, reigniting trade war with Canada ([Guardian](https://www.theguardian.com/world/2026/dec/31/trump-raises-tariffs-canadian-cars-auto-parts), [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-31/trump-plans-35-tariff-on-canadian-vehicles-and-parts))
• Virginia governor declares state of emergency to address cyber threats ([Guardian](https://www.theguardian.com/us-news/2027/jan/01/virginia-state-of-emergency-cyber-threats))
• Manhunt underway in Western Australia after one woman dies and another is hospitalized following an alleged armed attack ([Guardian](https://www.theguardian.com/australia-news/2027/jan/01/significant-police-operation-in-hunt-for-allegedly-armed-man-after-person-dies-ntwnfb))
• Mother of girl killed in Melbourne jet-ski strike calls for greater regulation of watercraft ([Guardian](https://www.theguardian.com/australia-news/2027/jan/01/mother-of-girl-killed-in-melbourne-jetski-strike-calls-regulation-ntwnfb))
• Deep snow hampers rescue efforts in avalanche-hit Kashmir region of Gund, Gul Sheikh ([Guardian](https://www.theguardian.com/world/2027/jan/01/rescue-efforts-avalanche-gund-gul-sheikh-kashmir))
• California begins the year drenched by a powerful winter storm bringing heavy rain and flood risk ([Guardian](https://www.theguardian.com/us-news/2027/jan/01/california-storm-rain))
• Storm Éric leaves 550,000 households without electricity in France; government urges maximum caution in affected departments ([Le Monde](https://www.lemonde.fr/planete/live/2027/01/01/en-direct-tempete-eric-la-gironde-et-les-landes-sont-passes-en-vigilance-rouge-pluie-inondation-des-craintes-autour-des-deplacements-des-vacanciers-en-montagne_6827295_3244.html))
• Lithuanian civilians train with weapons amid war preparations; volunteers say fear has turned to unity ([Le Monde](https://www.lemonde.fr/international/article/2027/01/01/ces-civils-lituaniens-qui-se-preparent-a-la-guerre-les-armes-a-la-main-je-n-ai-plus-peur-notre-unite-agit-comme-un-aimant_6827291_3210.html))
• U.S. Chief Justice John Roberts warns of dangers posed by threats to judges in year-end message ([Guardian](https://www.theguardian.com/us-news/2027/jan/01/john-roberts-us-supreme-court-threats))
• Trump seeks to invoke Cold War-era anti-communist law (1950 Internal Security Act) to target supporters of the Cuban government, drawing outcry and comparisons to McCarthyism ([Guardian](https://www.theguardian.com/us-news/2026/dec/31/trump-cuba-communist-law), [Guardian](https://www.theguardian.com/us-news/2027/jan/01/trump-anti-communist-law-reaction), [Le Monde](https://www.lemonde.fr/international/article/2027/01/01/donald-trump-exhume-une-loi-anticommuniste-de-la-guerre-froide-un-message-envoye-a-la-formation-de-zohran-mamdani-et-alexandria-ocasio-cortez_6827326_3210.html), [La Repubblica](https://www.repubblica.it/esteri/2027/01/01/news/trump_legge_anticomunista_70_anni_fa_cuba-425839008/))

**Politics and elections**
• Reform UK rapidly expands online advertising and launches hiring spree following a £72 million donation from crypto billionaires ([Guardian](https://www.theguardian.com/politics/2027/jan/01/reform-uk-rapidly-increases-online-ads-and-goes-on-hiring-spree-after-72m-donation), [Guardian](https://www.theguardian.com/politics/2027/j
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
