# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 10, 2026](reports/2026-12-10.md)**

*Last updated: 2026-12-10 01:25 UTC · Generated daily at 6:05 AM EST*

```
**Legible News – Daily Report**  
**December 10, 2026**

---

### Armed conflicts and attacks
• Houthis strike Saudi Arabia’s Kingdom Tower in Riyadh, marking the latest escalation in Red Sea tensions ([Guardian](https://www.theguardian.com/world/2026/dec/09/houthi-strike-kingdom-tower-latest-attack-riyadh-saudi-arabia))  
• Iran orders shutdown of government offices and businesses to conserve fuel as the U.S.–Israel war strains energy supplies ([Guardian](https://www.theguardian.com/world/2026/dec/09/iran-shuts-government-offices-businesses-to-conserve-fuel-as-us-israel-war-strains-energy-supplies))  
• Hundreds flee Haiti’s Carrefour crossroads as security forces intensify operations against gangs ([Guardian](https://www.theguardian.com/world/2026/dec/09/hundreds-flee-in-haiti-violent-gangs-carrefour))  
• Former Sudanese PM Abdalla Hamdok warns the world must act to prevent Sudan becoming a failed state “worse than Somalia” ([Guardian](https://www.theguardian.com/global-development/2026/dec/09/abdalla-hamdok-sudan-war-failed-state-worse-than-somalia-terrorism-refugees))  
• Vietnam accelerates development of homegrown military drones to reduce dependence on foreign arms ([Bloomberg](https://www.bloomberg.com/news/articles/2026-12-09/vietnam-bets-on-homegrown-drones-to-cut-reliance-on-foreign-arms))  
• Harvard administrator accused of acting as “propaganda” agent for Rwanda-backed M23 rebels in DRC, per expert analysis ([Guardian](https://www.theguardian.com/education/2026/dec/09/harvard-administrator-propaganda-rebel-group-m23))  
• Israeli Knesset set to vote Thursday on confidence in new government led by Gadi Eisenkot ([Guardian](https://www.theguardian.com/world/2026/dec/09/knesset-vote-new-israel-government-gadi-eisenkot-netanyahu); [Le Monde](https://www.lemonde.fr/international/article/2026/12/09/israel-la-knesset-se-reunira-jeudi-pour-un-vote-de-confiance-sur-la-formation-d-un-gouvernement-par-gadi-eisenkot_6819753_3210.html))  
• Russian Defence Ministry says Putin has made “liberation of Donetsk” a top priority as Ukraine war grinds on ([Le Monde](https://www.lemonde.fr/international/live/2026/12/09/en-direct-guerre-en-ukraine-la-visite-de-volodymyr-zelensky-a-paris-initialement-prevue-demain-est-reportee_6818765_3210.html))  
• NSW firefighter dies after deliberately crashing accelerant-filled car into Gold Coast apartment block in domestic-violence attack ([Guardian](https://www.theguardian.com/society/2026/dec/10/firefighter-dead-car-domestic-violence-fire-gold-coast-tugun-ntwnfb))  
• Four men arrested near RAF Fairford cleared of all criminal wrongdoing ([Guardian](https://www.theguardian.com/uk-news/2026/dec/09/four-men-arrested-near-raf-fairford-cleared-of-criminal-wrongdoing))  
• Venezuelan strike leader expresses shock after soldier’s Polymarket bets on Maduro’s ouster surface ([Bloomberg](https://www.bloomberg.com/news/articles/2026-12-09/maduro-strike-leader-in-shock-over-soldier-s-polymarket-bets))

---

### Politics and elections
• U.S. House passes bipartisan bill banning stock trading by senior government officials, their spouses and dependents ([Guardian](https://www.theguardian.com/us-news/2026/dec/09/house-stock-trading-restrictions-government-officials))  
• House approves stopgap funding measure, averting a government shutdown before the holiday deadline ([Guardian](https://www.theguardian.com/us-news/2026/dec/09/house-government-funding-bill))  
• Canada unveils “North Star” foreign-policy framework aimed at reducing strategic reliance on the United States ([Guardian](https://www.theguardian.com/world/2026/dec/09/canada-north-star-foreign-policy-plan-reliance-us))  
• Malaysia’s youth voters reshape political landscape as rival parties scramble for their support ahead of elections ([Bloomberg](https://www.bloomberg.com/news/articles/2026-12-09/malaysia-young-voters-reshape-politics-as-rival-parties-fight-for-their-support))  
• New Zealand High Court rules government’s net-zero emissions plan “vague” and unlawful, ordering a rewrite ([Guardian](https://www.theguardian.com/world/2026/dec/09/new-zealand-net-zero-emissions-plan-unlawful-high-court-rules-climate-action-nz))  
• German Chancellor Friedrich Merz furiously denies allegations that CDU rebels helped the far-right AfD seize power in Saxony-Anhalt ([Guardian](https://www.theguardian.com/world/2026/dec/09/germany-friedrich-merz-afd-saxony-anhalt); [Le Monde](https://www.lemonde.fr/international/article/2026/12/09/violemment-attaque-le-ch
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
