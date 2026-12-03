# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 3, 2026](reports/2026-12-03.md)**

*Last updated: 2026-12-03 13:16 UTC · Generated daily at 6:05 AM EST*

```
**Legible News — December 3, 2026**

---

### Armed conflicts and attacks
• Nvidia CEO Jensen Huang to testify publicly before U.S. Senate committee over alleged affair with suspected Chinese intelligence operative; lawmakers say prior testimony contradicted by company's top lawyer (The Guardian, Bloomberg)  
• Germany warns Russia’s latest strikes on Kyiv — including damage to German embassy — have “potential to escalate”; Defence Minister Boris Pistorius calls attack “provocative and absolutely unacceptable” (The Guardian, Le Monde)  
• At least 17 killed in Indonesia’s Papua region during violence linked to independence-anniversary protests (The Guardian)  
• Iran’s leaders vow to break U.S. naval blockade of Strait of Hormuz as government braces for anniversary protests (The Guardian)  
• UAE exits Sudan Quad alliance, hoping U.K. will lift veto on UAE candidate for UN Secretary-General (The Guardian)  
• ASIO warns Jewish communities in Australia face “heightened” terrorism threat as Hanukkah begins (The Guardian)  
• Kim Jong Un concludes first state visit to China with Xi Jinping’s backing, signalling deepening North Korea–China ties (Bloomberg)  
• Ukrainian drone strikes paralyse Russian refineries; Moscow promises fuel imports to compensate (La Repubblica)  
• Gaza documentary *NAZA* to stream free on The Guardian from 7 December (The Guardian)  
• Muslim peer in U.K. criticises decision to seat women behind screens at university Islamic society event (The Guardian)  
• Far-right parties across Europe seek to emulate Trump-style politics, analysis finds (The Guardian)  

### Disasters and accidents
• Thousands missing since Nepal’s catastrophic floods officially declared dead (The Guardian)  
• Record flu hospitalisations in England — twice last year’s level — put NHS under severe strain (The Guardian)  

### Politics and elections
• Reform UK received 89 % of all private political donations in U.K. last quarter, Electoral Commission figures show (The Guardian)  
• Native forest logging to cease in New South Wales by 2030, protecting 1.5 million hectares, if Labor wins state election (The Guardian)  
• ABC ombudsman to investigate Victorian election-night coverage after Greens leader files complaint (The Guardian)  
• Gambia’s unique marble-dropping voting system in action as voters head to polls (The Guardian)  
• Norway removes Nobel Peace Prize committee chair amid controversy over political pressure (La Repubblica)  
• France’s 2027 presidential campaign already showing “dangerous Trumpisation”, analysts warn (Le Monde)  
• Spain shifts further right than at any point since democracy returned; far-right Vox makes large gains among young men (Le Monde)  
• EU Commissioner Serafin addresses Warsaw European Conversation on enlargement and competitiveness (EU Newsroom)  

### International relations
• Major U.S. permitting-reform bill (“Baaja”) advances in Congress, promising faster approvals for energy and infrastructure projects — climate impact debated (The Guardian)  
• Trump–Putin agreement on Russian diesel deliveries to U.S. collapses (Le Monde)  
• Italian PM Meloni’s government navigates Israel–Gaza tensions; Israeli parliament manoeuvres around Netanyahu (La Repubblica)  
• Brazil’s Finance Minister Fernando Haddad relies on banker Trabuco to steer fiscal consolidation (Bloomberg)  
• Europe’s 2,900 current and planned data centres mapped for water, electricity and CO₂ impact (Le Monde)  
• British charity runner Mike Humphreys in critical condition after road incident in Colombia (The Guardian)  
• France condemned by European Court of Human Rights over 1975 assassination of Judge Renaud — violation of freedom of expression (Le Monde)  
• National homage to victims of 2022 Trappes racist attack held at Les Invalides; far-right RN attends despite controversy (Le Monde)  
• French radio regulator Arcom rebukes France Inter after presenter compares MP Jean-Philippe Tanguy to a rat (Le Monde)  
• Italian town Jolanda di Savoia — 3.5 metres below sea level — faces subsidence crisis (La Repubblica)  
• Paul Smith to leave entire estate to charitable foundation (The Guardian)  
• Ibrahim Mahama tops ArtReview’s power list for second consecutive year (The Guardian)  

### Law and crime
• One in three Australian workers experienced technology-facilitated abuse (deepfakes, spyware, harassment) in past three years, eSafety Commissioner finds (The Guardian)  
• China cracks down on “vulgar” and “homogeneous” AI-generated micro-dramas flooding short-video platforms (The Guardian)  

### Business and economy
• Vinted in talks to double valuation to €16 billion as second-hand fashion sales surge (The Guardian)  
• Ezra Klein on AI bottlenecks and the infrastructure race behind the boom (Bloomberg)  
• Cricut Joy 2 bundle discounted 30 % ahead of holidays (The Verge)  

### Science and technology
• Phase 2b trial shows efinopegdutide significantly reduces liver fat and fibrosis in metabolic dysfunction–associated steatohepatitis (The Lancet)  
• Nobiletin reduces cellular injury markers and restores BMAL1 expression in oxygen–glucose-deprived neuronal cells, suggesting stroke therapy potential (PLOS One)  
• Archaea study reveals reassignment of arginine codon CGA to translation stop with concerted aRF1 remodeling (bioRxiv)  
• New provirus group linking DHIV-1 and Haloferax Halfvol2 contains at least 26 members (bioRxiv)  
• Cluster-randomised trial in Tanzania tests blended digital parenting intervention to prevent child sexual violence and maltreatment at scale (The Lancet)  

### Health
• Record flu admissions strain English hospitals; NHS urges vaccination as winter peaks (The Guardian)  

### Sports
• Léon Marchand wins another world title and breaks 200 m butterfly short-course world record (Le Monde)  

### Society and culture
• Danish prison with Airbnb-style conjugal units studied as possible blueprint for English prison reform (The Guardian)  
• New Zealand hedgehog travels record 4 km in one night, highlighting invasive-species spread (The Guardian)  
• Saxophonist Bob Gay, who played with Prince, James Brown and Red Hot Chili Peppers, dies at 83 (Vice)  
• Three 1980s jangle-pop bands that shaped 1990s indie rock (Vice)  

---

*Sources: The Guardian, Bloomberg, Le Monde, La Repubblica, The Lancet, PLOS One, bioRxiv, The Verge, Vice, EU Newsroom. All stories published 2–3 December 2026 unless noted.*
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
