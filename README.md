# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 17, 2026](reports/2026-12-17.md)**

*Last updated: 2026-12-17 17:14 UTC · Generated daily at 6:05 AM EST*

```
**Legible News – Daily Report**  
**December 18, 2026**

---

### Armed conflicts and attacks
• **U.S. House overrides Trump veto of Epstein transparency bill** – The Republican-led House voted 311–104 to override President Trump’s veto of legislation requiring declassification of Jeffrey Epstein-related records, enacting the measure into law without his approval. The bipartisan vote saw 102 Republicans join Democrats. ([Guardian](https://www.theguardian.com/us-news/2026/dec/17/trump-veto-epstein-files-bills), [Le Monde](https://www.lemonde.fr/international/article/2026/12/17/affaire-epstein-une-large-majorite-de-deputes-republicains-et-democrates-votent-pour-contourner-le-veto-de-donald-trump-a-une-loi-sur-la-transparence_6822583_3210.html), [La Repubblica](https://www.repubblica.it/esteri/2026/12/17/news/trump_voto_camera_caso_epstein_repubblicani-425804502/))

• **Israel kills four UN peacekeepers in southern Syria** – The IDF acknowledged its forces “inadvertently” struck a UN Disengagement Observer Force (UNDOF) position near the Golan Heights, killing four peacekeepers. The UN Security Council condemned the incident. ([Guardian](https://www.theguardian.com/world/2026/dec/16/israel-kills-two-un-peacekeepers-southern-syria))

• **EU adopts 22nd sanctions package against Russia as Zelenskyy visits Brussels** – The bloc formalised new measures targeting Russia’s energy, metals, and financial sectors during the Ukrainian president’s visit, which included talks with NATO Secretary General Mark Rutte. ([Guardian](https://www.theguardian.com/world/live/2026/dec/17/ukraine-zelenskyy-brussels-europe-russia-eu-serbia-latest-news-updates), [Le Monde](https://www.lemonde.fr/international/live/2026/12/17/en-direct-guerre-en-ukraine-la-mer-noire-ne-sera-pas-concernee-par-les-treves-de-noel-et-du-nouvel-an-selon-le-kremlin_6821338_3210.html))

• **France and Germany conduct joint nuclear exercise “Poker”** – The drill, simulating a nuclear strike mission, marks a further step in Paris’s “advanced deterrence” cooperation with European partners. ([Le Monde](https://www.lemonde.fr/international/article/2026/12/17/avec-poker-un-exercice-de-raid-nucleaire-avec-l-allemagne-la-france-poursuit-pas-a-pas-la-construction-de-sa-dissuasion-avancee-avec-ses-partenaires-europeens_6822550_3210.html))

• **Israel approves new settlement expansion in occupied West Bank** – The government authorised construction of over 3,000 housing units across multiple settlements, drawing condemnation from the UN, EU, and Arab states. ([Guardian](https://www.theguardian.com/world/2026/dec/16/israel-settlement-expansion-west-bank-eisenkot-government))

• **Venezuela’s Maduro appears in U.S. court to press immunity claim** – Nicolás Maduro’s legal team argued the Venezuelan president enjoys head-of-state immunity in a case linked to narcotics-trafficking charges. ([Guardian](https://www.theguardian.com/world/2026/dec/17/nicolas-maduro-venezuela-immunity-court))

---

### Politics and elections
• **Philippine Senate convicts Vice President Sara Duterte** – The impeachment trial ended with a 19–5 vote, removing Duterte from office and barring her from holding public office, effectively ending her 2028 presidential bid. ([Guardian](https://www.theguardian.com/world/2026/dec/17/philippines-senate-convicts-sara-duterte-ends-her-2028-presidential-bid))

• **Mark Carney fined C$100 for undisclosed friendship with Telesat CEO** – Canada’s ethics commissioner ruled the former central-bank governor and Liberal leadership contender breached conflict-of-interest rules. ([Guardian](https://www.theguardian.com/world/2026/dec/17/mark-carney-100-dollars-fine-telesat-friendship))

• **One Nation candidate donates A$400,000 to own Victorian campaign, loses seat** – Allan Doensen’s self-funded bid failed to win a seat in the state parliament. ([Guardian](https://www.theguardian.com/australia-news/2026/dec/18/one-nation-allan-doensen-donation-victorian-election-campaign-ntwnfb))

• **Museveni’s son calls for repeal of Uganda’s anti-gay laws** – Gen. Muhoozi Kainerugaba said the 2023 Anti-Homosexuality Act “should be scrapped,” breaking with his father’s government. ([Guardian](https://www.theguardian.com/global-development/2026/dec/17/musevenis-son-calls-for-repeal-of-ugandas-draconian-anti-gay-laws))

• **Macron condemns Holocaust remarks by Le Pen’s father at tribute for survivor Ginette Kolinka** – The French president urged the nation to “combat in bloc the scourge of antisemitism” during a national ceremony at Les Invalides. ([Guardian](https://www.theguardian.com/world/2026/dec/17/ginette-kolinka-holocaust-survivor-tribute-macron-national-rally), [Le Monde](https://www.lemonde.fr/societe/live/2026/12/17/en-direct-hommage-national-a-ginette-kolinka-survivante-de-la-shoah-il-est-des-voix-et-des-visages-qui-traversent-le-temps-guident-dans-les-tempetes-dechirent-le-silence-le-temoignage-d-une-enseignante-aux-invalides_6822513_3224.html))

• **Andy Burnham unveils 10-year “revolution” plan for UK** – The Labour mayor proposed abolishing the House of Lords, rejoining the EU single market, and ending “Thatcherite” economics. ([La Repubblica](https://www.repubblica.it/esteri/2026/12/17/news/burnham_annuncia_suo_piano_decennale_per_regno_unito_cosi_tornera_la_speranza-425802725/))

• **Italy’s M5S rejects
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
