# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 13, 2026](reports/2026-12-13.md)**

*Last updated: 2026-12-13 02:44 UTC · Generated daily at 6:05 AM EST*

```
**December 13, 2026**

**Armed conflicts and attacks**
• Israeli airstrikes kill at least 10 in Gaza on Gadi Eisenkot’s first day as prime minister; a pregnant woman killed and her baby saved by emergency C-section in a separate strike on displacement tents (The Guardian, La Repubblica)
• Russian deserters describe “horror of Putin’s war,” testifying that over 100 soldiers died in their arms during combat in Ukraine (Le Monde)
• Trump raises voice at Zelenskyy in tense phone call, urging Ukrainian leader to travel to Moscow for peace talks, per Financial Times reporting (The Guardian)
• UK pledges continued support for Syria at UN Security Council, vowing to work with international partners for a “stable, prosperous and peaceful future” (GOV.UK)
• Two security guards killed, one critically wounded, in shooting at Milwaukee’s Da’wah Center mosque; suspect in custody (The Guardian)

**Disasters and accidents**
• Back-to-back heatwaves across Australia prompt “dangerous and life-threatening” warnings from meteorologists, with temperatures exceeding 45°C in multiple states (The Guardian)
• Massive explosions at a Serbian explosives factory near Belgrade kill 11, injure 1,770, and shatter windows across the industrial zone (The Guardian, Le Monde)
• Two dead and three critical after suspected drug overdoses at Sydney’s Epik dance music festival, where a pill-testing program was operating (The Guardian)
• Peru has lost nearly 60% of its glacier surface area over 62 years due to climate change, environment ministry reports (Le Monde)
• Measles outbreak spreads through US Amish communities, fueled by low vaccination rates and anti-vaccine sentiment (Le Monde)

**Politics and elections**
• Belgian Prime Minister Alexander De Croo resigns after coalition fails to agree on cost-cutting budget, triggering political crisis (The Guardian)
• UK Prime Minister Andy Burnham pledges youth clubs, libraries, and green spaces for deprived English towns in major domestic policy speech (The Guardian)
• Burnham attends G20 summit in Miami, seeking Trump backing for major debt-relief deal for poorer nations (The Guardian, The Guardian)
• Catalan separatist leader Carles Puigdemont returns to Spain after nine years in exile, faces arrest warrant and uncertain legal future (The Guardian, Le Monde)
• German protesters by the tens of thousands demonstrate against AfD’s entry into government in Saxony-Anhalt (Le Monde)
• French Ecologists party awaits results of internal consultation on whether to endorse Jean-Luc Mélenchon for 2027 presidential race (Le Monde)
• French economy minister Roland Lescure announces state and operators will shoulder “more than half” of €4B additional budget effort for 2027 (Le Monde)
• Israeli ultra-Orthodox party condemns Foreign Minister Yair Lapid for working during Shabbat, escalating coalition tensions (Le Monde)
• Macron inaugurates Guadeloupe’s new university hospital, announces mid-January meeting on drinking water crisis in French Antilles (Le Monde)
• JD Vance warns US CEOs that growing economic inequality could lead to socialism, urges AI-driven worker benefits (The Guardian)
• Steven Rattner outlines limited legislative path for new Democratic Congress before 2028 elections (Bloomberg)

**Law and crime**
• Man arrested in south London on suspicion of attempting to kidnap a three-year-old girl (The Guardian)
• Court denies Boston Marathon bomber Dzhokhar Tsarnaev’s request to retroactively remove two jurors from his trial (The Guardian)
• Italian sociologist Iavarone links youth knife violence to parental disengagement: “We speak to our children 20 minutes a week” (La Repubblica)

**Business and economy**
• Woolworths warns of pre-Christmas produce “gaps” as cyber-attack fallout continues to disrupt supply chains (The Guardian)
• Meta refuses to strike news-media bargaining deals with Australian publishers, dealing blow to Labor’s journalism-support plan (The Guardian)
• Canada and India sign “historic” free-trade agreement after years of negotiations (Le Monde)
• UK nuclear research agency suspends operations following cybersecurity breach (The Guardian)
• French health, labor, and economy ministries targeted by cyberattacks; no data stolen, officials say (Le Monde)
• Principal Financial Group 401(k) outage leaves customers unable to access accounts for days (CNBC)
• Engineer uses AI agent to run Hinge dating profile for 48 hours, secures 49 matches before two women detect the bot (Business Insider)

**Science and technology**
• Delphi study develops strategies for sustainable use of interventions for people with profound intellectual and multiple disabilities (PLOS One)
• Testing of Switch 2 screen protectors identifies top glass options for glossy and matte displays (The Verge)

**Health and environment**
• Gérard Filoche, historic figure of the French Socialist Party’s left wing, dies at 80 (Le Monde)
• Jean-Christophe Mitterrand, former African affairs adviser and eldest son of François Mitterrand, dies at 79 (Le Monde)

**International relations**
• World leaders gather in Miami for G20 summit hosted by embattled President Trump (The Guardian)
• UK seeks Trump administration support for major sovereign-debt restructuring for low-income countries (The Guardian)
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
