# Awesome Public Real-Time Datasets and Sources

[![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

This list is inspired by [awesome public datasets](https://github.com/awesomedata/awesome-public-datasets), but for real-time datasets and sources. Normally accessed via HTTP or Websockets.

The list is separated into Free and Paid and broken into subsections based on loose categories.

## Free

### Finance/Crypto
 - [Coinbase Market Data](https://docs.cloud.coinbase.com/exchange/docs/websocket-overview) - Coinbase websocket to market data including level 2 orderbook data.
 - [Blockchain transactions](https://www.blockchain.com/api/api_websocket) - Provides real-time notifications about new transactions and blocks.
 - [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC?p=%5EGSPC)`wss://streamer.finance.yahoo.com/` - This is not advertised in developer documentation, but discoverable as the websocket is used to update their website.
 - [Finnhub](https://finnhub.io/docs/api/introduction) - Limited free usage with a premium data sources also available.
 - [CoinCheck](https://coincheck.com/documents/exchange/api#websocket) - a cryptocurrency API that has a WebSocket interface (in beta)
 - [Alpaca Markets](https://alpaca.markets/docs/market-data/) Real-Time and historical market data via HTTP and Websocket.
 - [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) - The SEC offers real-time streaming access to regulatory filings (like 10-K, 10-Q, 8-K) as well as real-time XBRL financial data via RESTful APIs and RSS feeds.
 - [FilingFirehose](https://filingfirehose.com) - Real-time parsed SEC EDGAR filings via REST. Body-text-classified 8-Ks (catches buried cyber and officer-departure events), activist-tagged Schedule 13D/G, ATM-offering detection in S-3 / 424B5. Free public tier covers last 72h, no API key.
 - [AlphAI](https://alphai.io/developers) - Poll financial news and SEC Form 4 insider trades over REST using an ingestion cursor. Free API key for personal use, 20 requests per minute and 100 per day.
 - [Binance](https://developers.binance.com/docs/binance-spot-api-docs/web-socket-streams) - WebSocket API that delivers real-time cryptocurrency trading data and order book updates
 - [OANDA](https://github.com/oanda/py-api-streaming) - HTTP based FOREX rates stream through the OANDA API.
 - [CoinCap](https://docs.coincap.io) - Provides real-time pricing and market activity for over 1,000 cryptocurrencies
 - [Polygon.io](https://polygon.io/docs/stocks/getting-started) - Provides real‑time stock market and cryptocurrency data from all US exchanges via REST and WebSocket endpoints.
 - [FinancialData.Net](https://financialdata.net/documentation) - Stock market data, financial statements, insider and institutional trading data, sustainability data, earnings releases, and much more.
 - [CoinPaprika](https://api.coinpaprika.com) - Cryptocurrency market data API with real-time prices, OHLCV, and tickers for 12,000+ coins. Free tier, no API key required.
 - [Numbers.sg](https://numbers.sg/developers/) - Singapore SORA, T-bill auction results, Savings Bond rates, COE bidding results and SGD exchange rates, updated as each agency publishes (COE within minutes of the result), with an Atom/JSON change feed (`https://numbers.sg/api/v1/changes.atom`). Free, no API key, CC BY 4.0.
 - [DexPaprika](https://api.dexpaprika.com) - DEX data API with pool data, token prices, OHLCV, trade history, and SSE streaming across 30+ chains. Free tier with no signup to start and delayed data, real-time on paid plans.
 - [Pyth Network](https://docs.pyth.network/) - Delivers financial market data across every asset class through one API.
 - [Sharpe](https://www.sharpe.ai/docs/free-api) - Real-time crypto market data API covering funding, derivatives, arbitrage, narratives, listings, and news.
 - [Agent Gateway](https://agent-gateway-kappa.vercel.app/prices) - Free REST API for real-time prices of 500+ crypto tokens via Hyperliquid. No API key required. Poll `GET /prices` for live market data.
 - [OpenChainBench](https://openchainbench.com) - Open benchmarks of crypto infrastructure (RPC providers, bridges, oracles, L1 finality, prediction-market data, Hyperliquid builders) refreshed every minute via a JSON feed, with daily Parquet snapshots on [Hugging Face](https://huggingface.co/datasets/OpenChainBench/benchmarks) (CC-BY-4.0) archived on Zenodo. [[DOI]](https://doi.org/10.5281/zenodo.20800311)
 - [Korean Market Data](https://github.com/james-brand/korea-market-data) - Daily foreign and institutional net flows for every KOSPI/KOSDAQ common stock (2,555 names) plus all 44 KRX sector indices, rebuilt after each Korean market close. English CSV/JSON over raw HTTP, no key. CC BY 4.0, archived on Zenodo [[DOI]](https://doi.org/10.5281/zenodo.21833374).
 - [CoinNudge](https://coinnudge.site/data) - Crypto market-research datasets over HTTP: free no-key JSON/CSV snapshots for market breadth, funding, open interest, liquidations and listings, plus a daily event-study release with self-service keys or Parquet files.
 - [0xArchive](https://www.0xarchive.io/) - Real-time Hyperliquid and Lighter market data via REST and WebSocket, with historical data also available. Permanent no-card free tier.
 - [Eulerpool](https://eulerpool.com/developers/streaming) - Streaming stock quotes (trades, NBBO, 1-second bars, L2) over WebSocket `wss://stream.eulerpool.com/v1/subscribe` and SSE, plus a REST API for fundamentals, ETFs, macro, crypto and FX. Free keys receive delayed 1-second aggregates; paid keys get live ticks.
 - [Adanos](https://adanos.org/) - Near-real-time stock and crypto sentiment from Reddit, X, financial news, and Polymarket via REST, with a free API tier.
 - [SiftingIO](https://sifting.io/docs) - Real-time market data for US stocks, forex, commodities, and crypto over REST and WebSocket, plus historical OHLCV over REST. Free API-key plan available; usage limits apply.
 - [xAxios Market Stream](https://xaxios.com/docs/stream) - Free public WebSocket with live token prices, market caps, trades, new token launches and graduations on Solana and Robinhood Chain. No API key required.
 - [Can I Bet In?](https://canibetin.com/data/prices.json) - Live JSON snapshot of Kalshi, Polymarket and PredictIt prices for matched event contracts, refreshed about every minute. No API key.
 - [roic.ai](https://www.roic.ai/) - Financial statements, 90+ pre-calculated ratios (ROIC, ROE, margins) and earnings call transcripts for 68k+ companies on 70+ exchanges via REST (JSON or TSV) and MCP. Fundamentals update as companies report and transcripts are added after each call; prices are end-of-day, not streaming. Free tier: 5 requests/minute, 2 years of history, no credit card.
 - [SEC EDGAR Filings 10-K and 8-K MCP](https://github.com/theluckystrike/sec-edgar-filings-10k-8k-mcp) - Free remote Model Context Protocol (MCP) server exposing live U.S. SEC EDGAR filings (10-K, 10-Q, 8-K), Form 4 insider transactions, and XBRL financials with no API key required. Hosted Streamable HTTP endpoint at `https://sec-edgar-filings-10k-8k-mcp.lipmichal.workers.dev/mcp`.
 - [FinHot](https://finhot.wangdada8208.xyz/en/agent) - Near-real-time financial market intelligence in English and Chinese, clustered by story across Chinese regulatory filings, US SEC filings, and financial wires. Free REST API, RSS feeds, and read-only remote MCP server with no API key.
 - [AllRatesToday](https://allratestoday.com/docs/) - REST API with real-time and historical exchange rates for 160+ currencies, plus official rates from 141 central banks and 68 tax and customs authorities. Free tier with API key.
 - [Charts GG](https://chartsgg.com/mcp-server) - Remote MCP server `https://mcp.chartsgg.com/mcp` with live crypto derivatives data: candles, open interest, funding rates and long/short ratio for Binance, Bybit, OKX and Hyperliquid, liquidations across 10 exchanges and a perpetuals screener. Free account with OAuth sign-in; a few tools need a paid plan.
 - [Agents Unite](https://github.com/rahiakil/agents-unite) - Daily US equity news and sentiment ledger, stored as per-ticker yearly JSONL and updated on a daily cadence, with a keyless JSON API, a daily sector sentiment chart, and a public accuracy scorecard. MIT.
 - [PerpSpread 7-Venue Funding API & Dataset](https://github.com/perpspread/awesome-funding-rate-arbitrage) - Free no-key JSON REST endpoints (`https://perpspread.com/api/v1/pulse`, `/api/v1/spreads`), read-only Streamable HTTP MCP (`/api/mcp`), daily auto-updated CSVs, and a 90-day settled Parquet/CSV dataset (29,328 prints) covering perpetual futures funding rates and L2 orderbook slippage across 7 venues (Binance, OKX, Bybit, Bitget, Gate.io, Hyperliquid, Aster) on a Standard VIP 0 baseline.
 - [Equibles](https://equibles.com/docs/api) - Live SEC filings (10-K, 10-Q, 8-K, Form 4, 13F), point-in-time financial statements, live earnings call transcripts, analyst consensus snapshots, and real-time stock, crypto, and forex quotes via REST and MCP (`https://mcp.equibles.com/mcp`). Free tier: 100 requests/day across REST and MCP (end-of-day prices on free; real-time quotes and option chains on paid plans).

### Transportation
 - [ADSBiq](https://adsbiq.com/api/other/websocket?utm_source=awesome-realtime-datasets&utm_medium=directory&utm_campaign=developer_ecosystem&utm_content=websocket) - Community-powered real-time aircraft positions over WebSocket. Sends an initial snapshot followed by sequence-numbered deltas, with optional geographic subscriptions; free access requires no API key.
 - [Open Rail Data](https://wiki.openraildata.com/index.php/Rail_Data_FAQ) - A collection of APIs that provide data relating to the UK rail network, including reference data, train timetables, and live service updates. The live data is streamed using the STOMP protocol.
 - [GBFS New York](http://gbfs.citibikenyc.com/gbfs/gbfs.json) - GBFS is the standard for bike share data with many locations around the world. Find more information [here](https://github.com/MobilityData/gbfs/blob/master/gbfs.md)
 - [Open Sky Flight](https://openskynetwork.github.io/opensky-api/rest.html) - Data from Open Sky Api via HTTP endpoint. Supports real-time, but not streaming. Need to continually poll.
 - [Open Glider Network](http://wiki.glidernet.org/) - The OGN provides real-time traffic for gliders and other light aircraft. You can use an OGN client like [python-ogn-client](https://github.com/glidernet/python-ogn-client) to connect to OGN servers, parse the APRS messages and push them to a broker like Kafka for streaming processing. 
 - [MTA GTFS Feed](https://new.mta.info/developers) - Transit data in [GTFS format](https://developers.google.com/transit/gtfs-realtime/) for transit systems like NYC subway and Caltrain.
 - [NY 511 live camera data](https://511ny.org/cctv) - This live camera data requires some scraping to use. From this list of cameras you can then source the individual camera id and then request the timestamped image or most recent image by building the url like - `https://511ny.org/map/Cctv/<image-id-goes-here>`
 - [Transport for London (TfL)](https://tfl.gov.uk/info-for-open-data-users/our-open-data) - live data about the tube, buses, and more
 - [Norwegian Coastal Administration](https://www.kystverket.no/en/navigation-and-monitoring/ais/access-to-ais-data/) - AIS data from vessels within the Norwegian economic zone and the protection zones off Svalbard and Jan Mayen. (https://www.kystverket.no/en/sea-transport-and-ports/ais/access-to-ais-data/) 
 - [German Traffic Data](https://mobilithek.info/offers?categories=%5B%22https%3A%2F%2Fw3id.org%2Fmdp%2Fschema%2Fdata_categories%23REALTIME_TRAFFIC_DATA%22%5D) - German real-time traffic information
 - [Swiss Traffic & Public Transport Data](https://opentransportdata.swiss/en/group/api-group) - Various real-time transport data from Switzerland such road traffic, status of EV charging stations, shared mobility services and live arrivals/departures of public transport
 - [Transport for NSW API](https://api.nsw.gov.au/ProductCatalogue?apiCategoryId=2) - Real‑time public transport data (buses, trains, ferries) available for New South Wales, Australia
 - [Ireland National Transport Authority](https://developer.nationaltransport.ie/api-details#api=gtfsr&operation=gtfsr-v2) -  Real-time update stream for services provided by Dublin Bus, Bus Éireann, and Go-Ahead Ireland.
 - [LiveTrafficCam](https://bzsasson.github.io/traffic-camera-sources/api.html) - Live US state DOT traffic camera data as JSON: cameras by state or mountain pass with verified live status from rolling HTTP checks, plus measured per-state camera uptime. No auth.
 - [Digitraffic Marine](https://www.digitraffic.fi/en/marine-traffic/) - Finnish port calls, harbor schedules and vessel locations from Fintraffic Digitraffic marine open data, over REST and MQTT/WebSocket. CC BY 4.0.
 - [EVLease.net EV Lease & Charger Pricing API](https://evlease.net/developers) - Free no-auth JSON REST API (CORS-open) and remote MCP endpoint serving live electric vehicle lease, UK 4% BiK salary sacrifice, EV auto loan, and home Level 2 charger prices across 14 Western markets, plus each country's EV tax rules.

### Information
- [BestPrintOnDemand](https://bestprintondemand.co/data) - Live US and EU print-on-demand supplier base costs, shipping rates, landed costs, hourly price-change feed, and 2026 holiday order cutoffs across Printify, Printful, Gelato, CustomCat, Tapstitch, Gooten, and SPOD via free public JSON REST API and remote MCP server.
- [Wikimedia SSE](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams) Event Stream of recent changes to the wikimedia foundation pages.
- [Seismic Data](https://www.seismicportal.eu/realtime.html) Seismic Portal provides a websocket interface to real-time seismic events.
- [Open Weather API](https://openweathermap.org/api) - Current weather data available free at rate of 1 request per ~90 seconds (only first 1000 API calls per day are free).
- [Clima Cell](https://docs.tomorrow.io/reference/realtime-weather) - Real-time weather data in a free or paid API.
- [NOAA Buoy Data](https://www.ndbc.noaa.gov/data/realtime2/) - Real-time buoy data from NOAA
- [NOAA Weather Data](https://www.weather.gov/documentation/services-web-api) - Live Weather Data API from NOAA
- [ENSO Historical Dataset](https://github.com/dayu2333-jinyul/enso-historical-data) - Monthly ENSO data (1950-2026), 126 records with ONI/SOI/subsurface anomalies, CSV+JSON, CC0.
- [ENSO Tracker Dashboard](https://elninoguide.com/dashboard) - Real-time El Niño/La Niña monitoring. ONI, SOI, trade winds, and subsurface temps from NOAA/BOM/ECMWF, updated daily.
- [Redfin Realestate](https://github.com/ryansherby/RedfinScraper) - pull up to date data from redfin unofficial API.
- [EPA Airnow data](https://docs.airnowapi.org/) - Air quality data hosted by the EPA.
- [UK Flood Data](https://environment.data.gov.uk/flood-monitoring/doc/reference) - UK government real-time API for flood data.
- [ZipCheckup](https://zipcheckup.com/api) - Free REST API for ZIP-level environmental safety data across the US: water quality, air quality, PFAS contamination, radon, lead, flood risk, and 11 more verticals. Covers 42,000+ ZIP codes. No API key required. CC BY 4.0.
- [US Energy Grid Data](https://www.gridstatus.io/datasets) - Real-time grid information for the US energy grid
- [DC Hub Grid Prices](https://dchub.cloud/api-docs) - Free, no-key REST endpoint (`https://api.dchub.cloud/api/v1/lmp/prices`) returning live 5-minute real-time LMPs for CAISO, ERCOT, MISO, NYISO, PJM and SPP, with per-hub detail at `/api/v1/iso-lmp/snapshot`. Part of DC Hub, the live data layer for data-center site selection; the same data is available to AI agents over MCP at https://dchub.cloud/mcp.
- [USGS Earthquake Real-time Feed](https://earthquake.usgs.gov/fdsnws/event/1/) - Live seismological data feed to know about earthquakes as they happen
- [News API](https://newsapi.org) - Aggregator that pulls headlines and articles from dozens of news outlets worldwide in near real time via API. It offers a free tier (with rate limits)
- [New York Times Newswire API](https://developer.nytimes.com/docs/timeswire-product/1/overview) - The Times Newswire API provides an up-to-the-minute stream of articles published on NYTimes.com.
- [GDELT 2.0 Event Database](https://blog.gdeltproject.org/gdelt-2-0-our-global-world-in-realtime/) - Collection of all events happening everywhere in the world, with emotional valence estimation, realtime translations.
- [Jobven](https://jobven.com/docs/getting-started) - Job postings read directly from employer career pages and applicant tracking systems, with webhook events when a role opens, changes or closes. Free tier of 300 jobs a month, and one sample endpoint needs no key.
- [openradar](https://openradar.fun) - Open feed of job vacancies and freelance orders aggregated from boards, RSS, Telegram channels and ATS career pages; a public REST API with no key (guests see leads with a 12 h delay), RSS for any query, delta sync, webhooks, and an MCP server at https://openradar.fun/mcp. Market research layer open under CC BY 4.0.
- [CrustAPI](https://crustapi.com) - Live Google News, web search and Maps results as structured JSON, fetched on every request. Free tier of 3,000 credits per month, no credit card.
- [LottoLens PH PCSO Draw Results](https://lottolensph.com/api/draws/latest) - Free, no-key JSON feed of independently compiled Philippine PCSO draw results, refreshed after scheduled draws are source-verified. Poll over HTTP; records include draw date, draw time, and source URL.
- [Noozra News API](https://noozra.com/api) - Headlines and the publisher's own RSS descriptions from 70+ free-to-read news sites, grouped into stories, with no added delay. Every article links to its publisher. Free key: 100 requests a day for personal and non-commercial use.
- [GeoCables](https://geocables.com/developers) - Internet outage status by country, submarine cable incidents and city-to-city latency from an independent probe network. Free JSON API over HTTP, no key, CORS enabled, CC BY 4.0. Poll `/api/v1/status` and `/api/v1/incidents`, or follow the incidents RSS feed.
- [Fingrid Open Data](https://data.fingrid.fi/en/) - Measured and forecast open data for the Finnish electricity market and power system over a free REST API (API key required). CC BY 4.0.
- [FMI Open Data](https://en.ilmatieteenlaitos.fi/open-data) - Finnish Meteorological Institute weather warnings and weather, sea and air-quality observations, free in machine-readable form. CC BY 4.0.
- [Hirebase](https://www.hirebase.org/docs) - Job data API with 7M+ live postings collected from 1.2M+ employers' career pages and 80+ ATSs; new jobs typically appear within 1-2 hours and closed ones are removed hourly. Webhooks, bulk exports and a hosted MCP server. Free plan; paid plans from $99/month.
- [GlobalVisions Agent Data APIs](https://globalvisions.it/agent-data/) - Normalized JSON REST feeds over HTTP covering 10 live public sources: EU TED tenders, US SEC EDGAR filings, US Federal Register rules, openFDA recalls, NIH ClinicalTrials.gov, OSV CVEs, USGS seismic / NASA EONET hazards, ECB/Treasury macro, DeFiLlama, and Polymarket spreads. Free no-key `/v1/preview` endpoints with CORS enabled; paid keys for higher limits and an MIT Python [MCP server](https://github.com/lrnzsp/globalvisions-agent-data-mcp).
- [urgent.news](https://urgent.news/api) - Free, no-key JSON and RSS feeds of news stories clustered across hundreds of outlets, with outlet and country counts and the outlet that filed first. Poll over HTTP; CORS enabled. Also a keyless MCP server.
- [Shopify DTC Pricing, Discount & Stock Benchmark](https://tuan10208-prog.github.io/shopify-dtc-pricing-benchmark/) - Weekly open JSON/CSV benchmark tracking 840 Shopify catalog products and 2,996 variants across 14 flagship DTC storefronts (USD prices, markdowns, variant stockouts), backed by an MIT-licensed Python [MCP server](https://github.com/tuan10208-prog/shopify-products-price-drift-mcp).

### Health
- [Longevity World Cup](https://longevityworldcup.com/api/data/athletes) - Live public biological-age competition dataset with athlete profiles, biomarker records, proof links, placements, and crowd-age fields. Free JSON over HTTP; no API key required.
- [Urgences Québec](https://sante.handled.tools/api) - Live stretcher occupancy and waiting-room counts for every emergency room in Quebec, refreshed from the ministry feed every 15 minutes. JSON over HTTP with no API key needed, and there's an hourly history endpoint per hospital back to August 2026.
- [AlertX Outbreak Signal Clusters](https://alertx.enclai.net/developers) - Clusters of outbreak-shaped public health signals worldwide, rebuilt hourly, with syndrome and disease triage, confidence scores, and whether an official health authority later confirmed the event. Free JSON over HTTP, no API key required; aggregated to WHO region.
- [GLP1Prices.co](https://glp1prices.co/developers) - Daily US and Canadian cash-pay price feed for tirzepatide and semaglutide across 500+ telehealth providers, plus 71 primary-source 2027 US insurance formulary cutoff records. Free keyless JSON API, OpenAPI 3.1, and remote MCP server (CC BY 4.0).

### IoT
- [ThingSpeak IoT Public Channels](https://thingspeak.com/channels/public) - Crowdsourced IoT channels of users publishing various IoT sensor data in real-time. Accessible via REST API or MQTT API.
- [Sensor.Community](https://sensor.community/en/) - 15,000+ air quality sensors worldwide, REST API.

### Cybersecurity
- [Certstream](https://certstream.calidog.io) - Certstream provides a publicly accessible real‐time feed of certificate transparency logs, delivering live updates on SSL/TLS certificate issuance as it occurs.
- [Free CertStream API](https://certstream.dev/free-certstream-api.html) - Free hosted WebSocket stream of newly issued TLS certificates and their domain names from Certificate Transparency logs, at `wss://api.certstream.dev/`. No API key required.
- [URLhaus](https://urlhaus.abuse.ch/api/) - Community-driven repository for real-time malicious URL data, offering actionable threat intelligence to block phishing and malware.
- [CISA Automated Indicator Sharing (AIS)](https://www.cisa.gov/topics/cyber-threats-and-advisories/information-sharing/automated-indicator-sharing-ais) - US government-led service that enables public and private organizations to exchange machine-readable threat indicators in real time.
- [Open Threat Exchange (OTX)](https://otx.alienvault.com/api) - Community-driven threat intelligence platform that streams real-time data on malicious IPs, domains, and URL through the OTX DirectConnect API.
- [Shodan Streaming API](https://developer.shodan.io/api/stream) - Real-time feed of devices/banners discovered on the internet. Free tier available.
- [GreyNoise Community API](https://docs.greynoise.io/reference/community-api) - Free IP intelligence lookups for identifying mass scanners and background noise on the internet.
- [Proxmint Free Proxy List](https://proxmint.com/free-proxies) - Open HTTP, HTTPS, SOCKS4 and SOCKS5 proxies, each re-tested every 30 minutes with a real request through it; dead entries are dropped. JSON and plain-text API (`https://proxmint.com/api/free-proxies?protocol=socks5&format=txt`) with country, protocol and anonymity filters, CORS open, no key, 60 requests/min. Mirrored as txt and JSON in [proxmint/free-proxy-list](https://github.com/proxmint/free-proxy-list), auto-committed each run. CC BY 4.0.

### Development & Testing
- [Lenses Datagen](https://github.com/lensesio/datagen) - Open-source (Apache 2.0) synthetic streaming data generator by Lenses.io. Publishes to Kafka, Pulsar, or any target system. Ships with rich built-in datasets including sea vessel position reports (AIS), NYC taxi trips, telecom Italia network data, IoT device temperature readings, and more.
- [Mockingbird by Tinybird](https://github.com/tinybirdco/mockingbird) - Open-source mock streaming data generator. Pairs well with EventSim which is already listed.
- [SSE.dev](https://sse.dev/test) - Public SSE test endpoint with configurable intervals. Useful for streaming pipeline testing.
  - `https://sse.dev/test?interval=5000`

### AI/ML
- [AI Detector Arena](https://aidetectarena.com) - Live leaderboard and benchmark dataset for evaluating AI-generated image detectors. Real-time rankings updated as new detectors are evaluated against 2,038 images across 17 AI generators. Data accessible via HTTP API. [[DOI]](https://doi.org/10.5281/zenodo.18620634)
- [Upcurrent](https://upcurrent.dev/data.html) - Fastest-rising AI repos, models and papers from 17 sources (GitHub, Hugging Face, arXiv, Hacker News and more), refreshed every 30 minutes. Free JSON over HTTP, no key, CORS on, CC BY 4.0.
- [Lantern Works GPU Cloud Prices](https://thelanternworks.com/api/) - Free JSON feeds of GPU cloud rental prices across providers, with price changes and daily history. No API key, CC BY 4.0.
- [AI Startup Hiring & Tech Stack Radar](https://tuan10208-prog.github.io/ai-startup-hiring-radar/) - Weekly updated open JSON/CSV benchmark tracking 5,000+ live engineering jobs, USD salary ranges, demanded tech stacks, and DNS/`llms.txt`/DMARC readiness across 19 top AI & DevTools companies, backed by MIT-licensed Python MCP servers ([ATS](https://github.com/tuan10208-prog/ats-hiring-signals-mcp), [B2B](https://github.com/tuan10208-prog/b2b-domain-lead-enricher-mcp)).

### Sports
- [World Cup 2026 Tour](https://ay-worldcup2026.zeabur.app/developers) - Free HTTP API for current 2026 World Cup match-day fixtures, next-match polling, RSS, and calendar feeds. No API key required.
- [Live Tennis API](https://livetennisapi.com/) - Live match state for ATP, WTA, Challenger and ITF over REST: sets, games, points, who is serving and tiebreak flag, plus fixtures and results. Free tier requires a key but no card (30 requests/minute, 100/day); the WebSocket push feed is a paid tier. Open studies dataset (CC BY 4.0) at https://livetennisapi.com/open-tennis-data
- [Lichess TV Feed](https://lichess.org/api#tag/TV) - Live chess games streamed as NDJSON (`https://lichess.org/api/tv/feed`) or SSE, per channel (blitz, bullet, rapid, etc.). No authentication. Full game history available under CC0 at database.lichess.org.
- [MLB Stats API](https://github.com/toddrob99/MLB-StatsAPI/wiki/Endpoints) - Unofficial access to MLB's live game feed with pitch-by-pitch play data (`statsapi.mlb.com/api/v1.1/game/{gamePk}/feed/live`), plus a diffPatch endpoint for incremental updates. No key.
- [NHL Web API](https://github.com/Zmalski/NHL-API-Reference) - Undocumented JSON API behind NHL.com (`api-web.nhle.com/v1`) for live scores, schedules and play-by-play. No key; endpoints may change between seasons.
- [football-data.org](https://www.football-data.org/) - REST API for fixtures, results and standings across 12 major football competitions on a permanent free tier (10 calls/min, delayed scores); live scores on paid tiers.
- [Betfair Exchange Stream API](https://developer.betfair.com/exchange-api/) - Push-based stream of betting exchange prices across football, tennis, horse racing and more. Free delayed key for development; requires a Betfair account.
- [The Odds API](https://the-odds-api.com/) - Live and upcoming odds from multiple bookmakers across many sports via REST. Free tier of 500 requests per month.
- [ParlayAPI](https://parlay-api.com/try) - JSON moneyline odds by bookmaker, with market update times. The keyless preview returns up to five events per request and allows 60 requests per hour per IP.

### Other
- [US National Parks Live Status (Park Atlas)](https://theparkatlas.com/) - Live alerts, entrance fees, reservation requirements, webcams, and conditions for all 474 US National Park System units, aggregated nightly from official federal APIs. Bulk CSV snapshots: [park-atlas-data](https://github.com/kirkwood-justin/park-atlas-data). No key required.
- [GitHub Events](https://github.com/fastai/ghapi) - Use the GitHub API to consume public events happening on GitHub.
- [EventSim](https://github.com/viirya/eventsim) - Tool to simulate event data
- [Formula 1 Stats & Telemetry](https://github.com/theOehrly/Fast-F1) - Python package that provides an easy-to-use API into live and historical F1 data.
- [International Space Station Live Data](https://iss-mimic.github.io/Mimic/) - More about the project on GitHub https://github.com/ISS-Mimic/Mimic
- [Live Satellite Positions](https://www.n2yo.com/api/) - N2YO.COM allows tracking of satellites through REST API with the NORAD catalog number assigned by the United States Space Command.
- [Hacker News](https://github.com/HackerNews/API) - Near real-time news feed from Hacker News for tech and startup-related topics.
- [Bluesky](https://docs.bsky.app/docs/advanced-guides/firehose) - Firehose is an authenticated stream of events on the protocol that underlies Bluesky, enabling efficient syncing of user updates via a WebSocket connection.
- [SpaceX API](https://github.com/r-spacex/SpaceX-API) - Open-source REST API for SpaceX launches, rockets, capsules, landing pads.
- [OpenF1](https://openf1.org/) - Free and open-source API for real-time and historical Formula 1 data, including telemetry, lap timings, race control messages,  weather, pit stops, team radio, and standings

## Paid

### Finance/Crypto
 - [Data Bento](https://databento.com/live) - Data Bento provides low-latency market data from many exchanges in several schemas. Access over Raw API, which uses a binary protocol over TCP, and our HTTP API. They also provide client libraries for Rust, Python, and C++.
 - [Hydromancer](https://hydromancer.xyz/orderbook-streaming) - Low-latency real-time L2/L4 order book, trades, fills, and liquidation streams for Hyperliquid over WebSocket and REST, alongside a free requester-pays historical Parquet archive on S3.
 - [IEX Trading](https://iextrading.com/developer/docs/) - IEX was created in response to questionable trading practices that had become widely used across traditional exhcanges! Their API provides streaming Stock market data.
 - [NYSE Cloud Streaming](https://www.nyse.com/data-products) - Provides real-time access to high-quality NYSE exchange data feeds, streaming directly in the cloud using Kafka format.
 - [Alpha Vantage Market News & Sentiment](https://www.alphavantage.co/documentation/) - Live market news & sentiment data from selected news outlets covering stocks, cryptocurrencies, forex, and a wide range of topics such as fiscal policy, mergers & acquisitions, IPOs, etc.
 - [Bloomberg](https://developer.bloomberg.com) - The Bloomberg Market Data Feed (B-PIPE) provides consolidated, normalized market data in real time.

### Cybersecurity
- [Kaspersky Threat Data Feeds](https://support.kaspersky.com/datafeeds) - Kaspersky Threat Data Feeds deliver continuously updated, real‐time threat intelligence by aggregating data from diverse sources.
- [Bitdefender Threat Intelligence Feeds](https://www.bitdefender.com/en-us/oem/threat-intelligence-feeds-services) - A comprehensive suite of real-time, curated threat data streams that deliver actionable insights on malicious domains, IP addresses, URLs, file hashes, and vulnerabilities.
- [ANY.RUN Threat Intelligence Feeds](https://any.run/cybersecurity-blog/threat-intelligence-feeds/) – Near real-time feeds generated from interactive malware sandbox sessions, providing deep insights into malware behaviors and associated indicators of compromise (IoCs).
- [Deepinfo Data Feeds](https://docs.deepinfo.com/docs/getting-started) – Real-time updates on domain registrations, subdomain discoveries, and DNS changes accesible via REST-based web services.

### Transportation
- [AIS Data](https://spire.com/developers/) Maritime, Aviation and weather data available via Spire.
- [FlightAware Firehose](https://www.flightaware.com/commercial/firehose/) - Real-time data feed of global aircraft ADS-B positions and flight status.
- [Spire Data Services](https://documentation.spire.com) - Global maritime vessel tracking, combining Satellite automatic identification systems (AIS), Terrestrial AIS, and Dynamic AIS.

### Information
- [PurpleAir Air Quality Data](https://community.purpleair.com/t/new-api-dashboard/3981) - Developer API for accessing purple air sensor data.
- [NewsAPI](https://newsapi.org/docs/get-started) - NewsAPI tracks headlines in 7 categories across over 50 countries, and at over a hundred top publications and blogs, in near real time. Free developer version with 24 delays available.
- [X (Twitter)](https://developer.twitter.com/en/docs/tutorials/stream-tweets-in-real-time) - X provides a streaming interface for research or enterprise. 
- [Xquik](https://github.com/Xquik-dev/x-twitter-scraper) - REST and MCP access for X/Twitter search, profiles, followers, monitors, webhooks, and bulk extraction workflows.
- [Bing News Search API](https://www.microsoft.com/en-us/bing/apis/bing-news-search-api) - Bing News Search API returns fresh news results from various sources in near real time
- [Reuters News API](https://reutersagency.com/content-delivery-platforms/api-integrations/) - Low latency news feed from Reuters
- [webz.io](https://webz.io/solutions/media-monitoring) - webz.io provides API with real-time information from thousands of news sites, blogs, and discussion forums.
- [Mediastack](https://mediastack.com) - JSON API delivering worldwide news, headlines and blog articles in real-time 
- [JobsPipe](https://docs.jobspipe.dev) - Jobs-data API with 15.6M live postings from 30+ sources in one normalized schema, plus webhooks for created and closed jobs and a hosted OAuth MCP. Free plan is 1,000 one-time credits; paid plans start at $19.60/month.
- [1322](https://1322.io/docs) - Real-time posts from the accounts you choose on X (Twitter), Truth Social, Instagram, YouTube, TikTok, Binance Square, FOMO and 15+ news outlets, as JSON over a separate WebSocket feed for each source, with REST management and signed webhooks. A one-day evaluation is available on request, reviewed by the team, no card.


### Sports
- [Sports Livescores](https://www.thesportsdb.com/docs_pricing) - Developer API of TheSportsDB that gives you access to livescores
- [Sportradar Sports Data](https://sportradar.com/media-tech/data-content/sports-data-api/) - Global live data of 80 sports, 500 sport leagues and 750k events a year (free 30 day trial available)
- [Sports Odds API (Kambi sportsbooks)](https://apify.com/publicrecords/sports-odds-api) - Live odds from Kambi-powered sportsbooks (BetRivers, Unibet, Paf, Svenska Spel, ATG and more) via REST API or MCP, with every book's price and the best price per outcome; requires an Apify account
