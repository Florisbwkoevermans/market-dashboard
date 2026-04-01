# Market Dashboard

## Overzicht
Persoonlijk aandelenmarkt dashboard gebouwd in Python met Streamlit. Draait lokaal op `localhost:8501`. Toont live marktdata, Fear & Greed indicatoren, ETF analyse en waarderingsmetrics.

## Locatie
```
/Users/floriskoevermans/Documents/6. Claude/1. General/dashboard.py
```

## Opstarten
```bash
python3 -m streamlit run "/Users/floriskoevermans/Documents/6. Claude/1. General/dashboard.py" --server.port 8501
```

---

## Structuur — 3 tabbladen

### Tab 1: Marktoverzicht

#### Indices (apart chart per index, actuele punten)
| Index | Ticker |
|---|---|
| S&P 500 | ^GSPC |
| Nasdaq | ^IXIC |
| DAX | ^GDAXI |

#### Grondstoffen (apart chart per grondstof, actuele prijs)
| Grondstof | Ticker |
|---|---|
| Goud | GC=F |
| Zilver | SI=F |
| Olie WTI | CL=F |

#### Dollar Index
- DXY (DX-Y.NYB) — eigen sectie met chart

#### Macro — Obligaties & Rentes
- US 10Y en US 2Y rente in **één** gecombineerde grafiek
- Tickers: ^TNX (10Y), ^IRX (2Y)

#### Marktindicatoren (CNN Fear & Greed methodologie)
1. **Fear & Greed gauge** — score 0–100 met componentenbalk (staat als eerste)
2. **Safe Haven Demand** — 20-daags rendement spread SPY vs TLT
3. **Junk Bond Demand** — 20-daags rendement spread HYG vs LQD
4. **Market Volatility (VIX)** — VIX + 50-daags MA
5. **Put/Call Ratio** — niet beschikbaar via yfinance (CBOE vereist directe toegang)
6. **Stock Price Strength** — RSP equal-weight vs SPY cap-weight proxy
7. **Stock Price Breadth** — McClellan Volume Summation proxy (RSP EMA 19 − EMA 39)

---

### Tab 2: ETF Analyse

#### ETF lijst (~70 tickers)
Volledige lijst geselecteerd door gebruiker. Standaard leeg, selectie via multiselect dropdown.

| Ticker | Naam |
|---|---|
| ARKK | ARK Innovation ETF |
| ARKW | ARK Next Generation Internet ETF |
| ARGT | Global X MSCI Argentina ETF |
| ARTY | iShares Future AI & Tech ETF |
| BBH | VanEck Biotech ETF |
| BJK | VanEck Gaming ETF |
| BLOK | Amplify Blockchain Technology ETF |
| BOTZ | Global X Robotics & AI ETF |
| BUZZ | VanEck Social Sentiment ETF |
| CIBR | First Trust NASDAQ Cybersecurity ETF |
| DAPP | VanEck Digital Transformation ETF |
| ECH | iShares MSCI Chile ETF |
| EIDO | iShares MSCI Indonesia ETF |
| EEM | iShares MSCI Emerging Markets ETF |
| EPOL | iShares MSCI Poland ETF |
| ESPO | VanEck Video Gaming & eSports ETF |
| ETHA | iShares Ethereum Trust ETF |
| EVX | VanEck Environmental Services ETF |
| EWC | iShares MSCI Canada ETF |
| EWJ | iShares MSCI Japan ETF |
| EWW | iShares MSCI Mexico ETF |
| EWY | iShares MSCI South Korea ETF |
| EWZ | iShares MSCI Brazil ETF |
| FINX | Global X FinTech ETF |
| GNOM | Global X Genomics & Biotech ETF |
| IAI | iShares U.S. Broker-Dealers ETF |
| IAK | iShares U.S. Insurance ETF |
| IBB | iShares Biotechnology ETF |
| IBIT | iShares Bitcoin Trust |
| IBOT | VanEck Robotics ETF |
| ICLN | iShares Global Clean Energy ETF |
| IDRV | iShares Self-Driving EV & Tech ETF |
| IEZ | iShares U.S. Oil Equipment ETF |
| IFRA | iShares U.S. Infrastructure ETF |
| IGM | iShares Expanded Tech Sector ETF |
| IGV | iShares Expanded Tech-Software ETF |
| IHE | iShares U.S. Pharmaceuticals ETF |
| IHI | iShares U.S. Medical Devices ETF |
| IJH | iShares Core S&P Mid-Cap ETF |
| IJR | iShares Core S&P Small-Cap ETF |
| INDA | iShares MSCI India ETF |
| ITB | iShares U.S. Home Construction ETF |
| ITA | iShares U.S. Aerospace & Defense ETF |
| IDU | iShares U.S. Utilities ETF |
| IVV | iShares Core S&P 500 ETF |
| IYC | iShares U.S. Consumer Discretionary ETF |
| IYE | iShares U.S. Energy ETF |
| IYF | iShares U.S. Financial ETF |
| IYG | iShares U.S. Financial Services ETF |
| IYH | iShares U.S. Healthcare ETF |
| IYJ | iShares U.S. Industrials ETF |
| IYK | iShares U.S. Consumer Staples ETF |
| IYM | iShares U.S. Basic Materials ETF |
| IYR | iShares U.S. Real Estate ETF |
| IYW | iShares U.S. Technology ETF |
| IYZ | iShares U.S. Telecommunications ETF |
| LIT | Global X Lithium & Battery ETF |
| MADE | iShares U.S. Manufacturing ETF |
| MCHI | iShares MSCI China ETF |
| MEME | Roundhill Meme Stock ETF |
| NLR | VanEck Uranium & Nuclear ETF |
| NODE | VanEck Onchain Economy ETF |
| PPH | VanEck Pharmaceutical ETF |
| QAT | iShares MSCI Qatar ETF |
| QTUM | Defiance Quantum ETF |
| REMX | VanEck Rare Earth & Strategic Metals ETF |
| RTH | VanEck Retail ETF |
| SMH | VanEck Semiconductor ETF |
| SMHX | VanEck Fabless Semiconductor ETF |
| SOXX | iShares PHLX SOX Semiconductor ETF |
| TAN | Invesco Solar ETF |
| TUR | iShares MSCI Turkey ETF |
| UFO | Procure Space ETF |
| URNM | Sprott Uranium Miners ETF |
| VEU | Vanguard FTSE All World ex-US ETF |
| WCLD | WisdomTree Cloud Computing ETF |
| XT | iShares Future Exponential ETF |

#### Functies
- Geïndexeerde koersgrafiek (basis = 100) — max. 10 ETFs tegelijk
- Rendemententabel per periode (1M, 3M, 6M, 1J, 5J) — groen/rood kleurcodering
- Relatieve sterkte vs S&P 500
- Correlatiematrix (dagrendementen, heatmap)
- CSV export van koersdata

---

### Tab 3: Waardering

- Trailing P/E en Forward P/E voor S&P 500 (SPY), Nasdaq 100 (QQQ), DAX (EWG)
- P/E per geselecteerde ETF met bargrafiek
- Referentielijnen: historisch gemiddeld (15) en historisch hoog (25)

---

## Technische details

### Data bronnen
| Data | Bron | Cache TTL |
|---|---|---|
| Koersen, ETFs, indices | `yfinance` | 5 min |
| P/E ratio's | `yfinance` `.info` | 30 min |
| Fear & Greed berekening | yfinance (SPY, TLT, HYG, LQD, VIX, RSP, IWM) | 10 min |

### Chart eigenschappen
- **Muiswiel-zoom** op alle charts (omhoog = inzoomen, omlaag = uitzoomen)
- **Kruislijn** op hover (exacte datum + waarde zichtbaar)
- **Periodes**: 1M, 3M, 6M, 1J, 5J, 10J (indices/grondstoffen); 2J vast (sentiment indicatoren)
- CNN-stijl: witte achtergrond, lichte gestippelde gridlijnen, geen fill

### Packages
```
streamlit
yfinance
plotly
pandas
numpy
```

### Fear & Greed berekening (eigen implementatie CNN-methodologie)
| Component | Methode | Bron |
|---|---|---|
| Momentum 125d MA | S&P 500 vs 125-daags MA | ^GSPC |
| Momentum 50d MA | S&P 500 vs 50-daags MA | ^GSPC |
| Volatility (VIX) | VIX score geïnverteerd | ^VIX |
| Safe Haven Demand | 3-maands rendement SPY vs TLT | SPY, TLT |
| Junk Bond Demand | 3-maands rendement HYG vs LQD | HYG, LQD |
| Market Breadth | RSP vs SPY 3-maands rendement | RSP, SPY |
| Price Strength | IWM vs SPY 3-maands rendement | IWM, SPY |

### Bekende beperkingen
- **Put/Call ratio**: niet beschikbaar via yfinance; CBOE biedt dit niet gratis aan
- **EU 10Y rente**: niet beschikbaar via yfinance
- **NYSE breadth (echte highs/lows)**: niet beschikbaar; proxy via RSP/SPY gebruikt
- **McClellan**: proxy berekening, niet de officiële dataset

---

## Openstaande wensen / to-do
- Standaard ETF selectie instellen
- Mogelijk: automatisch opstarten bij login
