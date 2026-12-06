# Cronkite

[![Daily News Aggregation](https://github.com/tvanderb/Cronkite/workflows/Daily%20News%20Aggregation/badge.svg)](https://github.com/tvanderb/Cronkite/actions)

Automated news aggregation system that collects, filters, and generates daily reports from a multitude of sources from Reuters, to r/worldnews, to University of Manchester news, and everywhere in between.

https://github.com/user-attachments/assets/6ee4bab6-bf8e-4a5a-9289-20d9037d2339.mp4

## 📰 Latest Report

**[December 6, 2026](reports/2026-12-06.md)**

*Last updated: 2026-12-06 19:12 UTC · Generated daily at 6:05 AM EST*

```
**December 7, 2026**

**Armed conflicts and attacks**
• Israeli ultra-Orthodox leaders negotiate joining a coalition led by former military chief Gadi Eisenkot ahead of a Sunday deadline, potentially reshaping Israel’s governing majority ([Guardian](https://www.theguardian.com/world/2026/dec/06/israeli-ultra-orthodox-leaders-meet-eisenkot-for-coalition-talks-before-sunday-deadline))
• Saudi and Iranian officials engage in a rare public debate over regional conflicts, underscoring persistent tensions despite recent diplomatic overtures ([Bloomberg](https://www.bloomberg.com/news/articles/2026-12-06/top-saudi-and-iran-officials-spar-in-rare-public-debate-on-war))
• A former Australian soldier is confirmed killed by militants during an attack on the Barrick Gold Reko Diq mine in Pakistan; the Australian government condemns the assault ([Guardian](https://www.theguardian.com/australia-news/2026/dec/06/one-australian-hostage-killed-by-militants-in-pakistan-barrick-reko-diq-mine-attack))
• UK Defence Secretary John Healey affirms British support for Ukraine during President Volodymyr Zelenskyy’s visit to London, as Kyiv urges increased pressure on Moscow ([Le Monde](https://www.lemonde.fr/international/live/2026/12/06/en-direct-guerre-en-ukraine-volodymyr-zelensky-appelle-les-etats-unis-a-accentuer-la-pression-sur-vladimir-poutine_6818765_3210.html))
• Pro-Palestinian experts warn UK Foreign Secretary David Lammy that proposed sanctions on Israeli settlers will be ineffective without broader enforcement measures ([Guardian](https://www.theguardian.com/politics/2026/dec/06/uk-israeli-settlement-sanctions-pro-palestinian-experts-ed-miliband))
• UK prosecution of ousted Myanmar ambassador Kyaw Zwar Minn is criticized for undermining the International Court of Justice’s genocide ruling against Myanmar ([Guardian](https://www.theguardian.com/world/2026/dec/06/uk-prosecution-ousted-myanmar-ambassador-kyaw-zwar-minn-icj-genocide-ruling))
• Bondi Beach marks the first anniversary of Australia’s deadliest terror attack in years with a “We Are One” commemoration attended by survivors and officials ([Guardian](https://www.theguardian.com/australia-news/2026/dec/06/bondi-beach-anniversary-terror-attack-we-are-one-event-ntwnfb))

**Disasters and accidents**
• Nearly 5 million people across the US South are under tornado watches as severe storms sweep Arkansas and neighboring states ([Guardian](https://www.theguardian.com/us-news/2026/dec/06/tornado-arkansas-storms-south))
• The father of a UK man who died from apricot kernel poisoning calls for a ban on the sale of the kernels, which contain toxic cyanide compounds ([Guardian](https://www.theguardian.com/uk-news/2026/dec/06/apricot-kernel-poisoning-father-calls-for-ban-sale-uk))

**Politics and elections**
• US Senate Majority Leader Chuck Schumer announces he will retire in 2028 after surviving a leadership challenge, vowing to pursue a “Rooseveltian” legislative agenda in his final two years ([Guardian](https://www.theguardian.com/us-news/2026/dec/06/chuck-schumer-to-step-aside-in-2028-after-bid-to-oust-him-senate-democratic-leader), [Bloomberg](https://www.bloomberg.com/news/videos/2026-12-06/schumer-vows-to-fight-trump-before-2028-exit-video))
• UK Culture Secretary Lisa Nandy is expected to announce a decision on BBC licence fee reform within days, amid debate over whether streaming services should contribute ([Guardian](https://www.theguardian.com/media/2026/dec/06/bbc-licence-fee-streamers-not-comparable-poll-tax-minister))
• UK and South Africa sign an ambitious new cooperation framework at the 14th UK-SA Bilateral Forum, covering trade, climate, and security ([GOV.UK](https://www.gov.uk/government/news/joint-statement-uk-and-south-africa-agree-ambitious-new-programme-of-cooperation-at-the-14th-session-of-the-uk-sa-bilateral-forum-26-november-2026))
• French polling for the 2027 presidential election shows David Lisnard gaining ground while Marine Le Pen’s core support erodes ([Le Monde](https://www.lemonde.fr/politique/article/2026/12/06/enquete-electorale-presidentielle-2027-david-lisnard-confirme-sa-percee-le-socle-de-marine-le-pen-s-effrite_6818842_823448.html))
• Germany’s far-right AfD faces chaotic governance in Saxony-Anhalt three months after its electoral breakthrough, with internal disputes stalling policy implementation ([Le Monde](https://www.lemonde.fr/international/article/2026/12/06/allemagne-les-debuts-chaotiques-de-l-extreme-droite-en-saxe-anhalt-trois-mois-apres-sa-victoire_6818775_3210.html))
• Australian student Velankanni faces a $10,000 visa fee under Labor’s new migration rules, sparking debate over whether the changes are an overcorrection ([Guardian](https://www.theguardian.com/australia-news/2026/dec/07/velankanni-faces-a-10000-bill-to-stay-in-australia-while-studying-are-labors-visa-changes-an-overcorrection-ntwnfb))
• French Guiana marks the return of Kali’na and Arawak ancestral remains, which Indigenous leaders call the start of a broader struggle for recognition ([Le Monde](https://www.lemonde.fr/politique/article/2026/12/06/guyane-la-restitution-des-ancetres-kali-nas-et-arawaks-n-est-pas-la-fin-d-un-long-processus-mais-le-debut-d-un-combat-pour-la-reconnaissance-des-peuples-autochtones_6818838_823448.html))

**Law and crime**
• An Indian court ruling refusing to recognize a foreign divorce decree raises fears of bigamy prosecutions among the UK diaspora ([Guardian](https://www.theguardian.com/lifeandstyle/2026/dec/06/indian-courts-foreign-divorce-decree-bigamy-fears-diaspora-uk))
• NYPD searches for a man who punched a one-year-old child at a Brooklyn mall; the incident was captured on surveillance video ([Guardian](https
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
