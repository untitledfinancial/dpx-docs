---
title: Intelligence API
description: Per-call macro, climate, geopolitical, ESG, systemic risk, and predictive intelligence — x402 micropayments and API key access on intelligence.untitledfinancial.com.
---

Standalone per-call data product. 50 intelligence endpoints covering climate, planetary health, credit stress, supply chain, energy transition, entity ESG, financial shock cascades, structural geopolitical instability, commodity markets, sovereign debt, physical water risk, financial network topology, G10/EM currency stress, TNFD-aligned nature risk, butterfly effect cascade, tectonic structural stress, aftershock secondary waves, contagion network simulation, resonance phase alignment detection, gender-economic risk and opportunity signals, shipping and logistics stress, FX settlement corridor intelligence, regime transition probabilities, AI-sector volatility and positioning, debt-service and funding structure of AI-infrastructure filers, supplier customer concentration, counterparty what-if stress, loop sustainability, tiered AI electricity demand, prediction ledger, and causal signal graph.

**Base URL:** `https://intelligence.untitledfinancial.com`

**Auth:** x402 micropayments (USDC on Base) or API key — both accepted on every paid endpoint.

---

## Authentication

### x402 — crypto-native, no account required

Call any paid endpoint without headers. You'll receive a `402 Payment Required` with `paymentRequirements`. Attach a signed USDC payment as the `X-PAYMENT` header and retry.

```bash
# Step 1 — get payment requirements
curl https://intelligence.untitledfinancial.com/v1/intelligence/cascade
# → 402 with paymentRequirements

# Step 2 — pay and retry
import { withPaymentInterceptor } from 'x402-fetch';
import { createWalletClient, http } from 'viem';
import { base } from 'viem/chains';

const wallet = createWalletClient({ chain: base, transport: http() });
const fetchWithPayment = withPaymentInterceptor(fetch, wallet);

const res = await fetchWithPayment(
  'https://intelligence.untitledfinancial.com/v1/intelligence/cascade'
);
```

Payment asset: USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) on Base mainnet.

### API key — traditional

Pass `X-API-Key: <your-key>` on any paid endpoint. Rate limit headers returned on every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

```bash
curl https://intelligence.untitledfinancial.com/v1/intelligence/instability \
  -H "X-API-Key: your-key-here"
```

---

## Pricing

| Endpoint | Price | Cache | Category |
|---|---|---|---|
| `/v1/intelligence/macro-stress` | $0.15 | 1h | Financial |
| `/v1/intelligence/climate` | $0.25 | 24h | Climate |
| `/v1/intelligence/climate-pulse` | $0.25 | 3h | Climate |
| `/v1/intelligence/supply-chain` | $0.25 | 6h | Physical |
| `/v1/intelligence/energy-transition` | $0.25 | 24h | Physical |
| `/v1/intelligence/esg/:address` | $0.25 | 6h | Compliance |
| `/v1/intelligence/commodity` | $0.25 | 6h | Financial |
| `/v1/intelligence/sovereign-debt` | $0.25 | 12h | Financial |
| `/v1/intelligence/water-risk` | $0.25 | 12h | Physical |
| `/v1/intelligence/earth-systems` | $0.75 | 48h | Planetary |
| `/v1/intelligence/instability` | $0.75 | 24h | Geopolitical |
| `/v1/intelligence/mycelium` | $0.75 | 6h | Systemic |
| `/v1/intelligence/currency-stress` | $0.25 | 3h | Financial |
| `/v1/intelligence/biodiversity` | $0.25 | 24h | Compliance |
| `/v1/intelligence/cascade` | $0.75 | 2h | Financial |
| `POST /v1/intelligence/butterfly` | $0.75 | no-cache | Macro |
| `GET /v1/intelligence/tectonic` | $0.75 | 6h | Macro |
| `POST /v1/intelligence/aftershock` | $0.75 | no-cache | Macro |
| `POST /v1/intelligence/contagion` | $0.75 | no-cache | Macro |
| `GET /v1/intelligence/resonance` | $0.75 | 3h | Macro |
| `GET /v1/intelligence/gender-risk` | $0.75 | 12h | Structural |
| `GET /v1/intelligence/shipping-stress` | $0.25 | 4h | Physical |
| `GET /v1/intelligence/fx-settlement` | $0.25 | 1h | Financial |
| `GET /v1/intelligence/transition-risk` | $0.75 | 1h | Predictive |
| `GET /v1/intelligence/financed-emissions` | $0.25 | no-cache | Compliance |
| `GET /v1/intelligence/taxonomy-alignment` | $0.25 | no-cache | Compliance |
| `POST /v1/intelligence/tnfd-report` | $1.00 | no-cache | Compliance |
| `GET /v1/intelligence/ledger` | $0.25 | no-cache | Predictive |
| `GET /v1/intelligence/causal-graph` | $0.50 | 5min | Predictive |
| `GET /intelligence/48h-call` | $0.50 | 4h | Predictive |

Oracle feeds are **free** — no payment required.

---

## GET /v1/intelligence/climate — $0.25

50-year structural precipitation shift analysis across 10 global agricultural zones. Compares 2021–2023 vs 1972–1974 (ERA5 baseline). Maps anomalies to commodity exposure, food inflation cascades, migration pressure, and basket implications.

**Data source:** Open-Meteo Historical Archive (ERA5 reanalysis, 1940–present)

**Regions:** US Great Plains, US Corn Belt, Amazon/Cerrado, Sahel, South Asia (Ganges), Southeast Asia (Mekong), Murray-Darling, Central Asia (Aral Basin), East Africa, Mediterranean

**Response headers:** `X-DPX-Climate-Score` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-05-15T12:00:00Z",
  "cacheHit": false,
  "summary": {
    "globalFoodSystemRisk": "ELEVATED",
    "regionsAtRisk": 4,
    "criticalCommodities": ["wheat", "corn", "rice"],
    "cascadeSignals": ["Food inflation lead signal: ACTIVE"]
  },
  "regions": [
    {
      "name": "Sahel",
      "precipitationShiftPct": -31.2,
      "classification": "CRITICAL",
      "commodities": ["millet", "sorghum"]
    }
  ],
  "transmission": {
    "foodInflationPressure": "HIGH",
    "migrationPressure": "ELEVATED"
  }
}
```

---

## GET /v1/intelligence/earth-systems — $0.75

Planetary health dashboard with 50–100 year historical context. Earth Health Index (0–100) and proximity assessment for 9 known climate tipping points.

**Data sources:** NASA GISTEMP v4 (temp anomaly, 1880–present) · NOAA GML (CO₂ + CH₄, Mauna Loa) · NSIDC Arctic Sea Ice Index v3

**Response headers:** `X-DPX-Earth-Health-Index` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "sustainability": {
    "earthHealthIndex": 61,
    "planetaryStatus": "ELEVATED",
    "tippingPointAlert": "3 of 9 tipping points at HIGH or IMMINENT proximity"
  },
  "atmosphere": {
    "co2": { "currentPpm": 424.5, "signal": "CRITICAL" },
    "temperature": { "currentAnomalyC": 1.29, "distanceToParisC": 0.21 }
  },
  "tippingPoints": [
    { "name": "West Antarctic Ice Sheet", "proximityRisk": "IMMINENT", "threshold": "1.5°C" }
  ]
}
```

---

## GET /v1/intelligence/macro-stress — $0.15

Credit regime classification using 5 FRED series. Composite stress index (0–100) with lead signals for FX and commodity implications.

**FRED series:** BAMLC0A0CM (IG spreads) · BAMLH0A0HYM2 (HY spreads) · TEDRATE (TED spread) · VIXCLS (VIX) · DRTSCILM (C&I tightening)

**Regimes:** `EXPANSION` · `LATE_CYCLE` · `STRESS` · `CRISIS`

**Response headers:** `X-DPX-Stress-Index` · `X-DPX-Regime`

```json
{
  "stressIndex": 42,
  "regime": "LATE_CYCLE",
  "components": {
    "igSpread": { "value": 1.32, "signal": "WATCH" },
    "hySpread": { "value": 4.85, "signal": "ELEVATED" },
    "vix": { "value": 22.1, "signal": "WATCH" }
  },
  "leadSignals": {
    "fxImplication": "USD strength pressure on EM carries",
    "lookAheadWeeks": 6
  }
}
```

---

## GET /v1/intelligence/supply-chain — $0.25

Global shipping lane bottleneck scoring. NY Fed GSCPI combined with live water level data from four critical chokepoints.

**Data sources:** NY Fed GSCPI · WSV Pegelonline (Rhine/Kaub) · USGS (Mississippi/Memphis) · Open-Meteo (Panama Canal watershed) · NOAA CO-OPS (Great Lakes)

**Response headers:** `X-DPX-GSCPI` · `X-DPX-Regime`

```json
{
  "gscpiZScore": 1.24,
  "regime": "MODERATELY_STRESSED",
  "waterLevels": {
    "rhineKaub": { "levelCm": 112, "status": "LOW_WATER", "bottleneckRisk": "HIGH" },
    "mississippi": { "levelCm": 890, "status": "NORMAL", "bottleneckRisk": "LOW" }
  },
  "goodsInflationLeadSignal": "BUILDING — 4-6 week lag to CPI goods component"
}
```

---

## GET /v1/intelligence/energy-transition — $0.25

Structural energy shift intelligence. US renewable generation share, fossil demand curve trajectory, and grid carbon intensity by region.

**Data source:** EIA Electric Power Operational Data

```json
{
  "renewableSharePct": 23.4,
  "renewableTrend": "ACCELERATING",
  "fossilDemandCurve": "DECLINING",
  "signal": "ON_TRACK",
  "gridCarbonIntensity": { "us": 386, "eu": 241, "global": 436, "unit": "gCO2/kWh" }
}
```

---

## GET /v1/intelligence/esg/:address — $0.25

Entity-level ESG score from public compliance records. Pass any Ethereum address or 20-character GLEIF LEI.

**Data sources:** GLEIF (legal registration) · EPA ECHO (environmental violations + penalties) · OSHA (workplace incidents + citations)

**Weighting:** environmental-weighted composite blending environmental, governance, and social components. Exact weights are proprietary.

**Response headers:** `X-DPX-ESG-Score` · `X-DPX-ESG-Tier`

```bash
curl https://intelligence.untitledfinancial.com/v1/intelligence/esg/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984 \
  -H "X-API-Key: your-key"
```

```json
{
  "esgScore": 68,
  "tier": "ACCEPTABLE",
  "components": {
    "environmental": { "score": 72, "violations": 0, "riskLevel": "LOW" },
    "governance": { "score": 65, "riskLevel": "MODERATE" },
    "social": { "score": 70, "incidents": 1, "riskLevel": "LOW" }
  },
  "flags": [],
  "recommendedTier": "TIER_1 — preferred terms"
}
```

---

## GET /v1/intelligence/cascade — $0.75

**Shock Cascade — 7-layer financial shock propagation model**

Models how exogenous shocks move through the global financial system across 7 interconnected layers. Identifies what is already priced in, surfaces unpriced downstream effects, and tracks 8 episodic cascade scenarios.

**7 propagation layers:**

| Layer | Name | Key signals |
|---|---|---|
| L1 | Geopolitical / Exogenous Shock | Conflict events, sanctions, policy shocks |
| L2 | Energy & Commodities | Brent, WTI, gold, natural gas |
| L3 | Trade & Shipping | Baltic Dry Index, GSCPI, shipping lanes |
| L4 | Inflation & Monetary Policy | Breakevens, inflation expectations |
| L5 | Currency & Capital Flows | DXY, EM stress |
| L6 | Credit & Financial Conditions | IG/HY spreads, VIX |
| L7 | Risk Assets & DeFi | Crypto-finance correlation |

**Cascade types detected:**

| Type | Entry | Trigger |
|---|---|---|
| `MIDDLE_EAST_OIL_SHOCK` | L2 | Oil spike >12% + gold flight + shipping disruption |
| `TRADE_WAR_ESCALATION` | L3 | GSCPI >1.5 + Baltic Dry collapse + currency stress |
| `FINANCIAL_CONTAGION` | L6 | HY spreads >600bps + VIX >35 + EM currency stress |
| `FOOD_SUPPLY_CRISIS` | L2 | Climate shock + shipping lane compression + commodity spike |
| `ENERGY_TRANSITION_DISRUPTION` | L2 | Fossil supply disruption + accelerating renewable share |
| `EM_CURRENCY_CRISIS` | L5 | DXY surge >5% + EM debt stress + capital flight |
| `CENTRAL_BANK_POLICY_SHOCK` | L4 | Surprise rate pivot or yield curve inversion |
| `SOVEREIGN_DEBT_CRISIS` | L6 | Spread blowout >600bps + debt-to-GDP threshold + contagion |

**FRED series:** DCOILBRENTEU · DCOILWTICO · GOLDAMGBD228NLBM · DHHNGSP · BDIY · DTWEXBGS · T10YIE · EXPINF1YR

**Response headers:** `X-DPX-Systemic-Risk` · `X-DPX-Cascade-Status` · `X-DPX-Active-Cascades` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-05-15T12:00:00Z",
  "nervousSystem": {
    "systemicRiskScore": 67,
    "overallStatus": "ACTIVE_CASCADE",
    "activeCascadeCount": 1,
    "layers": [
      { "layer": 2, "name": "L2 — Energy & Commodities", "status": "SHOCK" },
      { "layer": 3, "name": "L3 — Trade & Shipping", "status": "ELEVATED" }
    ]
  },
  "activeCascades": [
    {
      "type": "MIDDLE_EAST_OIL_SHOCK",
      "label": "Oil Supply Shock — Brent up 14%",
      "confidence": "HIGH",
      "entryLayer": 2,
      "propagation": [
        { "layer": 2, "status": "ACTIVE", "pricedIn": true, "typicalLag": "hours" },
        { "layer": 3, "status": "FORMING", "pricedIn": false, "typicalLag": "days",
          "leadSignal": "Baltic Dry sustained move + GSCPI uptick" },
        { "layer": 4, "status": "EXPECTED", "pricedIn": false, "typicalLag": "4-8 weeks",
          "leadSignal": "10yr breakeven crossing 2.7%" }
      ],
      "unpricedEffects": ["Shipping cost transmission to goods CPI (4-6 week lag)"],
      "historicalAnalog": "2022 Russia-Ukraine energy shock",
      "timelineNarrative": "T+0: Energy repriced. T+1-2 weeks: tanker rerouting. T+4-8 weeks: breakeven move."
    }
  ],
  "unpricedRisks": ["Goods CPI second-derivative not yet in 10yr breakeven"],
  "systemicNarrative": "SYSTEMIC RISK: 67/100. Active cascade: Oil Supply Shock entering trade layer.",
  "earlyWarningSignals": ["Watch Baltic Dry for L3 activation"]
}
```

---

## GET /v1/intelligence/instability — $0.75

**Instability Origins — persistent structural instability intelligence**

Tracks major economies operating in a regime-level instability-generation mode. Unlike Shock Cascade (episodic events with resolution paths), these are structural states — they raise the baseline risk floor and amplify every cascade that fires while active.

**4 structural actors monitored:**

| Actor | Mode | Always present? | Trigger |
|---|---|---|---|
| United States | `TRADE_POLICY_VOLATILITY_AND_DOLLAR_WEAPONIZATION` | When score ≥ 20 | EPU + trade vol + fiscal |
| China | `EXPORT_CONTROLS_AND_CAPITAL_MANAGEMENT` | No | CNY/USD >7.25 or 30d depreciation >2% |
| Russia | `ENERGY_WEAPONIZATION_AND_SANCTIONS_EVASION` | Yes (since 2022-02-24) | Permanent; intensity from energy prices |
| European Union | `FISCAL_FRAGMENTATION_AND_POLITICAL_POLARIZATION` | No | BTP-Bund spread >200bps or EUR 30d decline >3% |

**US composite scores:**

| Score | Range | Composition |
|---|---|---|
| `usInstabilityScore` | 0–100 | EPU index (40%) + trade policy volatility (20%) + dollar weaponization (20%) + EPU trend (20%) |
| `fiscalDominanceScore` | 0–100 | Debt/GDP (40%) + deficit trend (30%) + inflation expectations (30%) |

**Data sources:**

| Series | Actor | Signal |
|---|---|---|
| USEPUINDXM | US | Baker-Bloom-Davis Economic Policy Uncertainty Index |
| BOPGSTB | US | Goods trade balance — tariff shock visible in 6-month swing |
| MTSDS133FMS | US | Monthly federal deficit — trend: DETERIORATING / STABLE / IMPROVING |
| GFDEGDP | US | Federal debt as % of GDP — fiscal dominance threshold >100% |
| DTWEXBGS | US | Trade-weighted USD — dollar weaponization signal |
| GOLDAMGBD228NLBM | US | London gold fix — reserve diversification signal |
| EXPINF1YR | US | 1yr inflation expectations |
| DEXCHUS | China | CNY/USD rate — PBOC intervention / capital pressure proxy |
| DCOILBRENTEU | Russia | Brent crude — energy weaponization intensity proxy |
| DHHNGSP | Russia | Henry Hub natgas — energy market stress co-signal |
| IRLTLT01ITM156N | EU | Italy 10yr yield — BTP-Bund spread numerator |
| IRLTLT01DEZ156N | EU | Germany 10yr yield — BTP-Bund spread denominator |
| DEXUSEU | EU | EUR/USD — currency stress signal |

**US structural scenarios:**

| Type | Trigger |
|---|---|
| `US_POLICY_INSTABILITY` | EPU HIGH or EXTREME + usInstabilityScore ≥ 30 |
| `US_FISCAL_DOMINANCE_RISK` | Debt/GDP >100% + deficit deteriorating or inflation >2.5% + fiscalDominanceScore ≥ 30 |

**Intensity levels:**

| Level | Condition |
|---|---|
| `ACUTE` | usInstabilityScore ≥ 70 or fiscalDominanceScore ≥ 70 |
| `ELEVATED` | ≥ 45 on either score |
| `MODERATE` | ≥ 20 on either score |
| `LOW` | Below thresholds |
| `NONE` | No data available |

**Response headers:** `X-DPX-US-Instability` · `X-DPX-Fiscal-Dominance` · `X-DPX-Instability-Intensity` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-05-15T12:00:00Z",
  "usInstabilityScore": 74,
  "fiscalDominanceScore": 58,
  "overallIntensity": "ACUTE",
  "origins": [
    {
      "actor": "United States",
      "mode": "TRADE_POLICY_VOLATILITY_AND_DOLLAR_WEAPONIZATION",
      "intensity": "ACUTE",
      "ongoingSince": "2025-01-20",
      "keySignals": [
        "EPU index: 312 (EXTREME)",
        "Debt/GDP: 124.3%",
        "Federal deficit trend: DETERIORATING",
        "DXY 30d: +3.2%",
        "Gold 30d: +8.1%"
      ],
      "absorptionOutlook": "LOW",
      "historicalComparisons": [
        "2018-19 trade war — EPU peaked 250+",
        "1971 Nixon shock — unilateral USD regime change",
        "2022 SWIFT exclusion — reserve diversification acceleration"
      ]
    },
    {
      "actor": "Russia",
      "mode": "ENERGY_WEAPONIZATION_AND_SANCTIONS_EVASION",
      "intensity": "MODERATE",
      "ongoingSince": "2022-02-24",
      "keySignals": [
        "Sanctions regime ongoing since Feb 2022",
        "Brent crude: $82.4/bbl",
        "Brent 30d: +4.1%"
      ],
      "absorptionOutlook": "LOW"
    }
  ],
  "scenarios": [
    {
      "type": "US_POLICY_INSTABILITY",
      "label": "US Policy Instability — Regime-Level Uncertainty Export",
      "confidence": "HIGH",
      "entryLayer": 1,
      "propagation": [
        { "layer": 1, "status": "ACTIVE", "pricedIn": true,
          "evidence": "EPU at 312 — classified EXTREME" },
        { "layer": 3, "status": "FORMING", "pricedIn": false,
          "leadSignal": "US import price index, container rerouting (China→Vietnam→US)" },
        { "layer": 4, "status": "FORMING", "pricedIn": false,
          "leadSignal": "Core goods CPI acceleration" }
      ],
      "unpricedEffects": [
        "Full tariff pass-through to consumer goods CPI (3-6 month lag)",
        "Central bank reserve diversification reducing USD demand structurally"
      ],
      "historicalAnalog": "2025 Trump tariff escalation, 2018 trade war, 1971 Nixon shock",
      "timelineNarrative": "Persistent regime. Trade pass-through develops 1-3 months. Currency/capital effects forming. Resolution requires multi-quarter policy consistency."
    }
  ],
  "dataAsOf": {
    "epuDate": "2026-04-01",
    "tradeDate": "2026-04-15",
    "deficitDate": "2026-04-30"
  },
  "systemicNarrative": "US at ACUTE instability (74/100). Fiscal dominance elevated (58/100). Russia permanent sanctions regime at MODERATE energy intensity. Both structural — no near-term resolution path.",
  "watchList": [
    "FOMC communications for 'unusual uncertainty' language",
    "TIC data for foreign UST holding drawdowns",
    "BRICS trade settlement in non-USD currencies"
  ]
}
```

---

## GET /v1/intelligence/climate-pulse — $0.25

Near-real-time temperature anomaly and drought conditions across 8 US economic regions. Updated every 3 hours. Maps conditions to commodity supply, energy demand, and labor productivity impacts.

**Regions:** Pacific Northwest · California · Southwest · Mountain West · Great Plains · Midwest · Southeast · Northeast

**Response headers:** `X-DPX-Climate-Signal` · `X-DPX-Heat-Regions` · `X-DPX-Drought-Regions` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-06T14:00:00Z",
  "cacheHit": false,
  "summary": {
    "overallSignal": "WATCH",
    "regionsWithHeatAnomaly": 3,
    "regionsWithDrought": 2,
    "commoditySignal": "BUILDING — grain and energy demand pressure",
    "laborProductivityImpact": "MODERATE"
  },
  "regions": [
    {
      "name": "Southwest",
      "tempAnomaly": 2.8,
      "droughtSeverity": "EXTREME",
      "commodityImpact": ["citrus", "almonds", "solar generation"],
      "signal": "ALERT"
    }
  ]
}
```

---

## GET /v1/intelligence/commodity — $0.25

Multi-commodity stress index covering energy, agricultural, and critical mineral markets. Returns regime classification, per-commodity analysis, cross-commodity correlation, and a forward inflation lead signal.

**Commodities:** Oil (Brent/WTI) · Natural gas · Gold · Wheat · Corn · Copper

**Regimes:** `CALM` · `MODERATE` · `STRESSED` · `CRISIS`

**Response headers:** `X-DPX-Commodity-Stress` · `X-DPX-Commodity-Regime` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-06T12:00:00Z",
  "cacheHit": false,
  "stressIndex": 58,
  "regime": "STRESSED",
  "commodities": {
    "oil": { "value": 91.2, "signal": "ELEVATED", "monthlyChange": "+8.4%" },
    "gold": { "value": 2340, "signal": "WATCH", "flightToSafety": true },
    "wheat": { "value": 612, "signal": "STRESSED", "droughtExposure": "HIGH" },
    "copper": { "value": 4.82, "signal": "NORMAL", "demandRegime": "MODERATE" }
  },
  "crossCommoditySignal": "Energy-agriculture correlation elevated — stagflation risk building",
  "inflationLeadSignal": "ACTIVE — 4-6 week lag to CPI goods component",
  "narrative": "Energy and agricultural complex under simultaneous stress. Gold flight-to-safety signal active."
}
```

---

## GET /v1/intelligence/sovereign-debt — $0.25

Debt sustainability and default risk assessment for major sovereigns. Returns debt/GDP trajectories, fiscal deficit trends, yield dynamics, systemic contagion risk, and settlement corridor impact.

**Sovereigns:** United States · European Union · United Kingdom · Japan

**Response headers:** `X-DPX-Sovereign-Regime` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-06T06:00:00Z",
  "cacheHit": false,
  "systemicSignals": {
    "globalDebtRegime": "FISCAL_STRESS",
    "contagionRisk": "MODERATE",
    "settlementImpact": "USD and JPY corridors carry elevated sovereign risk premium"
  },
  "sovereigns": {
    "US": {
      "debtToGdp": 124.3,
      "fiscalDeficitTrend": "DETERIORATING",
      "yieldDynamic": "BEAR_STEEPENING",
      "sustainabilityScore": 38,
      "signal": "WATCH"
    },
    "Japan": {
      "debtToGdp": 261.0,
      "fiscalDeficitTrend": "STABLE",
      "yieldDynamic": "YCC_PRESSURE",
      "sustainabilityScore": 28,
      "signal": "ELEVATED"
    }
  },
  "narrative": "US and Japan present the largest sovereign debt risks. UK deficit consolidating. EU periphery spread stable but fragile."
}
```

---

## GET /v1/intelligence/water-risk — $0.25

Physical water stress across 6 major economic regions. Drought severity, sector-level exposure mapping, TNFD-aligned physical risk rating, and forward supply chain impact signals.

**Regions:** US Southwest · US Midwest · Western Europe · South Asia · East Asia · Sub-Saharan Africa

**Sectors assessed:** Agriculture · Semiconductors · Beverages · Energy

**Response headers:** `X-DPX-Water-Stress` · `X-DPX-TNFD-Rating` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-06T06:00:00Z",
  "cacheHit": false,
  "globalStressIndex": 62,
  "regions": {
    "usSouthwest": {
      "droughtSeverity": "EXTREME",
      "stressScore": 84,
      "sectors": {
        "agriculture": "CRITICAL",
        "semiconductors": "HIGH",
        "beverages": "HIGH"
      }
    },
    "southAsia": {
      "droughtSeverity": "MODERATE",
      "stressScore": 58,
      "sectors": { "agriculture": "HIGH", "energy": "MODERATE" }
    }
  },
  "tnfdAlignment": {
    "physicalRiskRating": "HIGH",
    "disclosureRecommendation": "Material physical risk — TNFD LEAP process recommended for water-dependent portfolios"
  },
  "narrative": "US Southwest and South Asia driving elevated global water stress. Semiconductor and agricultural supply chains most exposed."
}
```

---

## GET /v1/intelligence/mycelium — $0.75

**Mycelium Network Oracle — financial system network topology**

Models the global financial system as a living network and detects crisis formation from network topology before it surfaces in market data, typically 6–14 weeks ahead.

**The biological model:** In nature, mycelium threads connect trees, transfer nutrients, propagate stress signals, and reroute around dead zones. The fruiting body (the visible mushroom) is the *last* thing to appear — the crisis you see is the end product of underground processes that began weeks earlier. This oracle maps that structure to financial markets.

| Mycelium | Financial System |
|---|---|
| Nodes | Markets, economies, sectors, funding markets |
| Threads | Capital flow channels, correspondent banking, trade finance |
| Nutrient flow | Liquidity |
| Stress signal | Spread widening, FX stress, credit tightening |
| Dead zones | Sanctioned corridors, failed correspondent networks |
| Fruiting body | The visible crisis — the last thing to surface |

**What makes this distinct from Shock Cascade:** Cascade is reactive — what happens when a shock hits. Mycelium is structural — the health of the network before anything happens. It detects which threads are thinning, where dead zones are forming, and which nodes are under stress 6–14 weeks before the crisis surfaces in market data.

**6 network nodes monitored:**
- US Treasury / Interbank Funding
- EM Dollar Funding
- European Sovereign / Fiscal Nodes
- Global Trade Finance
- Crypto/DeFi Bridge to Traditional Finance
- Asian Capital Flows

**Network regimes:** `HEALTHY` · `THINNING` · `STRESSED_CONNECTIVITY` · `DEAD_ZONE_FORMING` · `FRUITING_BODY_IMMINENT`

**Data sources:** FRED (funding markets, credit spreads, FX) · BIS SDMX API (credit-to-GDP gaps for US/EU/CN) · IMF DOTS (bilateral trade volumes for US/CN)

**Response headers:** `X-DPX-Network-Health` · `X-DPX-Network-Regime` · `X-DPX-Fruiting-Body-Risk` · `X-DPX-Lead-Time-Weeks` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-06T12:00:00Z",
  "cacheHit": false,
  "networkHealth": 61,
  "regime": "STRESSED_CONNECTIVITY",
  "nodes": {
    "usTreasuryFunding": {
      "name": "US Treasury / Interbank Funding",
      "connectivity": 84,
      "nutrientFlow": "ADEQUATE",
      "stressSignal": "NORMAL",
      "status": "ROBUST",
      "context": "TED spread 0.28% — interbank funding healthy"
    },
    "emDollarFunding": {
      "name": "EM Dollar Funding",
      "connectivity": 42,
      "nutrientFlow": "RESTRICTED",
      "stressSignal": "ELEVATED",
      "status": "THINNING",
      "deadZones": ["RUSSIA_SWIFT_EXCLUSION", "IRAN_CORRESPONDENT_NETWORK"],
      "context": "DXY at 107.2 — dollar elevated; EM funding threads thinning"
    }
  },
  "threadHealth": {
    "thinningThreads": [
      "EM Dollar Funding → Global Trade Finance",
      "DeFi Liquidity → TradFi Risk Markets"
    ],
    "deadZones": ["RUSSIA_SWIFT_EXCLUSION", "IRAN_CORRESPONDENT_NETWORK"],
    "newConnections": [
      "India UPI → Southeast Asia Payment Corridors",
      "Stablecoin Corridors → Cross-Border Settlement (DPX, USDC)"
    ]
  },
  "fruitingBodyRisk": {
    "probability": 0.34,
    "leadTimeWeeks": 10,
    "mostLikelyType": "EM_CURRENCY_CRISIS",
    "underground": "Dollar funding stress in EM corridors has been building for 8 weeks — visible only as modest FX volatility. Network topology suggests fruiting body forming.",
    "historicalAnalog": "2013 Taper Tantrum — EM dollar funding stress preceded visible currency moves by 6–10 weeks"
  },
  "networkNarrative": "Financial mycelium showing thinning threads in EM dollar funding (connectivity 42/100) and stress in DeFi-TradFi bridge. US Treasury node robust. Pattern matches pre-stress network topology seen before 2013 Taper Tantrum."
}
```

---

## GET /v1/intelligence/currency-stress — $0.25

G10 and EM currency stress assessment. Returns a dollar regime classification, per-currency stress signals, capital flow direction by corridor, and settlement corridor impact for cross-border payments.

**Currencies:** USD · EUR · GBP · JPY · CHF · CAD · AUD · NZD · SEK · NOK + 10 major EM pairs

**Data sources:** FRED (DTWEXBGS, DEXUSEU, DEXJPUS, DEXCHUS, DEXUSUK) · Open-Meteo FX proxies · IMF/BIS capital flow indicators

**Response headers:** `X-DPX-Dollar-Regime` · `X-DPX-Currency-Stress` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-07T09:00:00Z",
  "cacheHit": false,
  "dollarRegime": "STRONG_USD",
  "stressIndex": 61,
  "g10": {
    "EUR": { "signal": "WATCH", "30dChange": "-1.8%", "capitalFlowDirection": "OUTFLOW" },
    "JPY": { "signal": "STRESSED", "30dChange": "-3.2%", "interventionRisk": "HIGH" },
    "GBP": { "signal": "NORMAL", "30dChange": "-0.4%", "capitalFlowDirection": "STABLE" }
  },
  "emergingMarkets": {
    "CNY": { "signal": "WATCH", "pbocPressure": "ELEVATED" },
    "BRL": { "signal": "STRESSED", "carryRisk": "HIGH" }
  },
  "settlementCorridorImpact": {
    "USD_EUR": "ELEVATED_FX_COST — strong dollar widening corridor spread",
    "USD_JPY": "VOLATILE — intervention risk within 2-3 weeks",
    "USD_EM": "HIGH — EM outflows creating settlement friction"
  },
  "narrative": "Dollar regime: STRONG_USD. JPY stress elevated with BOJ intervention risk. EM corridor friction highest since Q1 2025."
}
```

---

## GET /v1/intelligence/biodiversity — $0.25

TNFD-aligned nature risk assessment. Returns IUCN Red List species threat signals by sector exposure, habitat integrity indices, and SFDR PAI 7 biodiversity-sensitive area data for portfolio compliance.

**Data sources:** IUCN Red List API (species counts) · World Bank (forest area indicator) · FRED. See [Data lineage and methodology](/guides/data-lineage/).

**Frameworks:** TNFD LEAP · SFDR PAI 7 · CSRD ESRS E4

**Response headers:** `X-DPX-Biodiversity-Risk` · `X-DPX-TNFD-Rating` · `X-DPX-Cache-Hit` · `X-DPX-Generated`

```json
{
  "generatedAt": "2026-06-07T00:00:00Z",
  "cacheHit": false,
  "globalBiodiversityIndex": 42,
  "tnfdRating": "HIGH",
  "iucnSignals": {
    "criticallyEndangered": 847,
    "endangered": 4218,
    "trend": "DETERIORATING",
    "hotspots": ["Amazon Basin", "Southeast Asia", "Sub-Saharan Africa"]
  },
  "sectorDependencyMatrix": {
    "agriculture": { "dependencyScore": 91, "exposureLevel": "CRITICAL" },
    "pharmaceuticals": { "dependencyScore": 78, "exposureLevel": "HIGH" },
    "financialServices": { "dependencyScore": 34, "exposureLevel": "MODERATE" }
  },
  "sfdPai7": {
    "biodiversitySensitiveAreaExposure": "ELEVATED",
    "disclosureFlag": true,
    "affectedRegions": ["Amazon", "Congo Basin", "Indo-Burma"]
  },
  "narrative": "Global biodiversity index at 42/100. Agriculture and pharma supply chains carry critical nature dependency risk. SFDR PAI 7 disclosure flag active for Amazon and Congo Basin exposure."
}
```

---

## POST /v1/intelligence/butterfly — $0.75

**Butterfly Effect Cascade Intelligence**

Models how an initial perturbation propagates through the interconnected web of climate, geopolitical, economic, and commodity systems. Pass an origin event and magnitude; receive a time-ordered cascade chain showing which downstream systems are hit, in what sequence, with what attenuated signal strength — plus an AI synthesis of the highest-impact transmission paths.

**25 nodes across 4 domains:**

| Domain | Nodes |
|---|---|
| Climate | drought, flood, carbon price shock, wildfire, coastal/sea-level stress, heatwave |
| Geopolitical | sanctions regime, armed conflict, trade tariffs, regime change, election shock, port blockade |
| Economic | central bank rate decision, inflation shock, sovereign debt stress, banking stress, currency crisis, recession |
| Commodity | crude oil, natural gas, grain/food, rare earth/lithium, copper, water scarcity, fertilizer |

**Node discovery:** `GET /v1/intelligence/butterfly` returns all valid node IDs and descriptions.

**Request:**

```bash
# Discover valid origin nodes
curl https://intelligence.untitledfinancial.com/v1/intelligence/butterfly \
  -H "X-API-Key: your-key"

# Run a cascade
curl -X POST https://intelligence.untitledfinancial.com/v1/intelligence/butterfly \
  -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{
    "origin": "geo.conflict",
    "eventType": "Middle East escalation — Strait of Hormuz threat",
    "magnitude": 75,
    "horizonHours": 168
  }'
```

**Parameters:**

| Field | Type | Required | Description |
|---|---|---|---|
| `origin` | string | ✓ | Node ID (e.g. `geo.conflict`, `climate.drought`, `macro.rate_decision`) |
| `eventType` | string | ✓ | Free-text description of the specific event |
| `magnitude` | number | ✓ | Shock intensity 1–100. 100 = maximum plausible shock. 40–60 = significant but not extreme. |
| `horizonHours` | number | — | Time horizon in hours (1–720). Default: 168 (1 week). |

```json
{
  "origin": {
    "id": "geo.conflict",
    "label": "Armed Conflict Escalation",
    "domain": "geopolitical",
    "description": "Active conflict or significant military escalation in a resource region"
  },
  "eventType": "Middle East escalation — Strait of Hormuz threat",
  "inputMagnitude": 75,
  "horizonHours": 168,
  "cascade": [
    {
      "node": { "id": "commodity.oil", "label": "Crude Oil Price Shock", "domain": "commodity" },
      "magnitude": 67.5,
      "arrivalHours": 1,
      "via": ["geo.conflict"],
      "mechanism": "Supply disruption in energy-producing region, risk premium spike"
    },
    {
      "node": { "id": "commodity.gas", "label": "Natural Gas Supply Disruption", "domain": "commodity" },
      "magnitude": 56.3,
      "arrivalHours": 2,
      "via": ["geo.conflict"],
      "mechanism": "Pipeline infrastructure at risk, transit routes disrupted"
    },
    {
      "node": { "id": "macro.inflation", "label": "Inflation Shock", "domain": "economic" },
      "magnitude": 48.8,
      "arrivalHours": 12,
      "via": ["geo.conflict", "commodity.oil"],
      "mechanism": "Energy cost pass-through to transport, manufacturing, food"
    }
  ],
  "synthesis": "The armed conflict escalation transmits primarily through the energy complex...",
  "computedAt": "2026-06-08T14:00:00.000Z"
}
```

---

## GET /v1/intelligence/tectonic — $0.75

**Tectonic Stress Intelligence**

Maps the slow-moving structural forces that are invisible until they rupture. Where butterfly traces an acute shock over hours, tectonic tracks latent pressure building over years and identifies how close each fault line is to its threshold.

**22 fault lines across 5 domains:**

| Domain | Fault Lines |
|---|---|
| Demographic | G7 population aging, structural labour shortage, EM urbanisation stress, pension system solvency |
| Fiscal | Global debt supercycle, central bank credibility erosion, dollar reserve dominance erosion, wealth inequality ratchet |
| Environmental | Desertification / land degradation, aquifer / groundwater depletion, permafrost thaw / methane release, biodiversity / ecosystem collapse |
| Infrastructure | Physical infrastructure decay, electrical grid fragility, digital infrastructure concentration, water / sanitation infrastructure failure |
| Geopolitical (structural) | Western alliance fragmentation, institutional legitimacy erosion, nuclear proliferation risk, resource nationalism / weaponisation, global demographic power imbalance |

**Request:**

```bash
curl https://intelligence.untitledfinancial.com/v1/intelligence/tectonic \
  -H "X-API-Key: your-key"
```

**Response (abbreviated):**

```json
{
  "summary": {
    "byStatus": { "RUPTURED": 0, "CRITICAL": 3, "ELEVATED": 8, "BUILDING": 9, "STABLE": 2 },
    "avgStress": 57,
    "mostUrgent": ["Pension System Solvency", "Global Debt Supercycle", "G7 Population Aging"],
    "regime": "ELEVATED_STRESS"
  },
  "faultLines": [
    {
      "node": {
        "id": "fiscal.debt_supercycle",
        "label": "Global Debt Supercycle",
        "domain": "fiscal",
        "baselineStress": 71,
        "accumulationRate": 2.2,
        "threshold": 88
      },
      "currentStress": 78.4,
      "yearsToRupture": 4.4,
      "status": "ELEVATED",
      "transferredFrom": ["demo.aging_g7"]
    }
  ],
  "ruptureSequence": [
    { "nodeId": "demo.pension_solvency", "label": "Pension System Solvency", "domain": "demographic", "yearsToRupture": 2.7 },
    { "nodeId": "fiscal.debt_supercycle", "label": "Global Debt Supercycle", "domain": "fiscal", "yearsToRupture": 4.4 }
  ],
  "synthesis": "The most advanced fault lines are concentrated in the fiscal-demographic nexus...",
  "generatedAt": "2026-06-11T00:00:00.000Z"
}
```

**Regime classifications:** `CASCADING_RUPTURE` (≥3 ruptured) → `PRE_RUPTURE` (≥4 critical) → `ELEVATED_STRESS` (avg ≥65) → `BUILDING` (avg ≥50) → `STABLE`

---

## POST /v1/intelligence/aftershock — $0.75

**Aftershock Intelligence**

Models the secondary waves that follow a primary cascade event. The 2008 financial crisis caused an immediate cascade; the sovereign debt crisis of 2010–12 was its aftershock. COVID supply shock of 2021 was the aftershock of 2020 stimulus. This endpoint maps that secondary structure.

**Three-wave model:**

| Wave | Horizon | Characterisation |
|---|---|---|
| Wave 1 | 0–72h | Immediate secondary effects — panic buying, capital controls, retaliatory sanctions, displacement |
| Wave 2 | 1–4 weeks | Policy response distortions — reserve releases that create rebounds, stimulus that overshoots, austerity that triggers unrest |
| Wave 3 | 1–6 months | Structural realignments permanently locked in — supply chain reconfiguration, energy transition acceleration, alliance restructuring, reserve currency shifts |

**Request:**

```bash
curl -X POST https://intelligence.untitledfinancial.com/v1/intelligence/aftershock \
  -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{
    "origin": "geo.conflict",
    "eventType": "Middle East escalation — Strait of Hormuz disruption",
    "magnitude": 75,
    "elapsedHours": 48,
    "horizonHours": 4320
  }'
```

**Parameters:**

| Field | Type | Required | Description |
|---|---|---|---|
| `origin` | string | ✓ | Node ID of the primary event — same IDs as butterfly endpoint |
| `eventType` | string | ✓ | Description of the original event |
| `magnitude` | number | ✓ | Original shock intensity 1–100 |
| `elapsedHours` | number | — | Hours elapsed since the primary event. Default: 24 |
| `horizonHours` | number | — | Forward analysis horizon in hours. Default: 4320 (6 months) |

**Response (abbreviated):**

```json
{
  "primaryEvent": {
    "origin": "geo.conflict",
    "eventType": "Middle East escalation — Strait of Hormuz disruption",
    "inputMagnitude": 75,
    "elapsedHours": 48
  },
  "summary": {
    "totalAftershocks": 9,
    "amplified": 4,
    "rebounds": 2,
    "structural": 3
  },
  "waves": {
    "wave1": {
      "label": "Immediate (0–72h)",
      "count": 2,
      "events": [
        {
          "node": { "id": "social.hoarding", "label": "Panic Buying / Hoarding Behaviour" },
          "magnitude": 52.5,
          "offsetHours": 6,
          "type": "amplified",
          "mechanism": "Consumer panic buying amplifies commodity shortages beyond supply disruption"
        }
      ]
    },
    "wave2": { "label": "Policy response (1–4 weeks)", "count": 4, "events": [ "..." ] },
    "wave3": { "label": "Structural realignment (1–6 months)", "count": 3, "events": [ "..." ] }
  },
  "synthesis": "The conflict's secondary wave structure is now dominated by the policy response layer...",
  "computedAt": "2026-06-11T00:00:00.000Z"
}
```

**Event types:** `amplified` = continued or intensified pressure; `rebound` = stabilisation driven by policy or market correction; `structural` = permanent change regardless of near-term stabilisation.

---

## POST /v1/intelligence/contagion — $0.75

**Contagion Intelligence**

Epidemiological R-value model for macro-financial shock network propagation. Where butterfly maps the path of a shock, contagion models whether that shock self-amplifies or is contained — using the same mechanics as epidemiology: exposure density, resilience (immunity), viral load, and transmission rates between nodes.

**30 nodes across 6 domains:**

| Domain | Nodes |
|---|---|
| Financial | US banking, EU banking, EM banking, shadow banking / non-bank finance, sovereign bond markets, FX markets, crypto / DeFi |
| Real Economy | US economy, China economy, EU economy, EM economies, global trade / supply chains |
| Commodity | Energy markets, food / agricultural markets, critical minerals, shipping lanes |
| Policy | US Federal Reserve, ECB, IMF / World Bank, G20 coordination |
| Social | Political stability, consumer confidence, labour markets, social cohesion |
| Infrastructure | Digital / financial infrastructure, energy grid, transport / logistics, water / sanitation |

**GET** `/v1/intelligence/contagion` — free node discovery  
**POST** `/v1/intelligence/contagion` — paid simulation ($0.75)

**Request:**

```bash
# Node discovery (free)
curl https://intelligence.untitledfinancial.com/v1/intelligence/contagion \
  -H "X-API-Key: your-key"

# Run simulation
curl -X POST https://intelligence.untitledfinancial.com/v1/intelligence/contagion \
  -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{
    "origin": "fin.us_banking",
    "magnitude": 70,
    "epochs": 8,
    "interventionStrength": 0
  }'
```

**Parameters:**

| Field | Type | Required | Description |
|---|---|---|---|
| `origin` | string | ✓ | Origin node ID — GET endpoint for valid values |
| `magnitude` | number | ✓ | Initial shock intensity 1–100 |
| `epochs` | number | — | Weeks to simulate (1–12). Default: 8 |
| `interventionStrength` | number | — | Policy intervention effectiveness 0–1 (0 = none, 0.5 = moderate, 1.0 = maximum). Default: 0 |

**Response (abbreviated):**

```json
{
  "origin": { "id": "fin.us_banking", "label": "US Banking System", "domain": "financial" },
  "regime": "SPREADING",
  "summary": {
    "peakSystemR": 1.42,
    "peakAtWeek": 3,
    "finalSystemR": 0.78,
    "finalActive": 4,
    "finalRecovered": 11,
    "contained": true
  },
  "superspreaders": [
    { "id": "fin.fx_markets", "label": "FX / Currency Markets", "outboundPotential": 8.9 },
    { "id": "com.energy_markets", "label": "Global Energy Markets", "outboundPotential": 8.4 }
  ],
  "epochs": [
    { "epoch": 1, "systemR": 1.42, "activeInfections": 5, "newInfections": 4, "recovered": 0 }
  ],
  "synthesis": "The US banking shock peaked at R=1.42 in week 3, crossing the epidemic threshold...",
  "computedAt": "2026-06-11T00:00:00.000Z"
}
```

**Regime classifications:** `PANDEMIC` (peak R ≥ 2.5) → `EPIDEMIC` (≥ 1.5) → `SPREADING` (≥ 1.0) → `CONTAINED` (≥ 0.5) → `SUPPRESSED` (< 0.5)

---

## GET /v1/intelligence/resonance — $0.75

**Resonance Intelligence**

Detects when multiple independent cycles are oscillating in phase — amplifying each other rather than cancelling. A 40mph wind that oscillates at the Tacoma Narrows Bridge's natural frequency was enough to collapse it. Macro systems have natural frequencies too: the credit cycle, the dollar cycle, ENSO, the commodity supercycle, the conflict cycle. When these align, ordinary-magnitude forces combine into non-linear outcomes.

**28 oscillating signals across 5 domains:**

| Domain | Signals |
|---|---|
| Financial | Credit cycle, dollar cycle, volatility regime, EM capital flow cycle, leverage cycle, real estate / property cycle, dollar doom loop |
| Economic | Business cycle, inflation cycle, fiscal impulse, productivity wave, labour vs capital share cycle, debt-deflation spiral risk |
| Geopolitical | Hegemonic power transition, conflict cycle, nationalism / globalisation pendulum, sanctions cycle, institutional legitimacy cycle |
| Climate | ENSO (El Niño / La Niña), Atlantic Multidecadal Oscillation, Arctic amplification trend, South Asian monsoon variability, global drought cycle |
| Commodity | Commodity supercycle, oil price cycle, food price cycle, industrial metals / green transition cycle |

**Request:**

```bash
curl https://intelligence.untitledfinancial.com/v1/intelligence/resonance \
  -H "X-API-Key: your-key"
```

**Response (abbreviated):**

```json
{
  "summary": {
    "systemResonanceScore": 62,
    "regime": "HIGH_RESONANCE",
    "resonantPairs": 14,
    "clusters": 3,
    "criticalClusters": 1,
    "approachingAlignment": 5
  },
  "clusters": [
    {
      "id": "cluster_1",
      "signals": ["fin.credit_cycle", "fin.leverage_cycle", "econ.business_cycle"],
      "labels": ["Global Credit Cycle", "Financial Leverage Cycle", "Global Business Cycle"],
      "domains": ["financial", "economic"],
      "avgPhaseDiff": 18.4,
      "combinedAmplitude": 65,
      "amplificationFactor": 2.3,
      "historicalAnalogs": ["2008 Global Financial Crisis", "2020 COVID crash"],
      "dangerLevel": "HIGH"
    }
  ],
  "approachingAlignment": [
    {
      "signalA": "cli.enso", "signalB": "com.food_price_cycle",
      "currentDiff": 48.2, "quartersToAlignment": 3,
      "mechanism": "ENSO disruption is the primary driver of food price spikes — in-phase = food crisis"
    }
  ],
  "synthesis": "The current resonance configuration is dominated by a fiscal-financial cluster...",
  "generatedAt": "2026-06-11T00:00:00.000Z"
}
```

**Regime classifications:** `RESONANCE_CASCADE` (score ≥ 80) → `HIGH_RESONANCE` (≥ 60) → `ELEVATED_RESONANCE` (≥ 40) → `MODERATE_RESONANCE` (≥ 20) → `LOW_RESONANCE`

---

## GET /v1/intelligence/gender-risk — $0.75

**Gender Risk & Opportunity Intelligence**

Maps the structural relationship between gender-based violence, legal discrimination against women, and economic/financial outcomes — across 18 countries and 6 regions. The signal runs in two directions, and both are returned.

**Risk signal:** High GBV prevalence suppresses female labour force participation → productivity loss → GDP drag (modelled at 1.3–3.7% of GDP). Economic stress (unemployment, savings collapse) feeds back into elevated domestic violence rates — a measurable, markets-relevant loop. Countries with Women Business and Law Index below 70 show an average 1.2pp higher sovereign spread vs peers at the same income level.

**Opportunity signal:** Countries improving on GBV indicators, closing LFPR gender gaps, and strengthening women's legal rights generate investable growth signals. Rising female LFPR precedes GDP growth; improving Law Index correlates with FDI inflows; financial inclusion of women expands consumer credit markets. The largest untapped labour reserve in the global economy is women not yet in the workforce.

**Data sources:**
- WHO GHO `SDGIPV12M` — SDG 5.2.1 intimate partner violence prevalence (past 12 months, 2023)
- World Bank WDI — Female and Male LFPR (`SL.TLF.CACT.FE/MA.ZS`)
- World Bank WDI — Women Business and the Law Index (`SG.LAW.INDX`, 0–100)
- World Bank WDI — Women in Parliament % (`SG.GEN.PARL.ZS`)
- World Bank WDI — GDP per capita (`NY.GDP.PCAP.CD`), Gini coefficient (`SI.POV.GINI`)
- FRED — US female LFPR, unemployment rate, CPI, consumer sentiment (economic stress feedback)

**Countries covered:** India, Bangladesh, Pakistan, Nigeria, Ethiopia, Kenya, DRC, Tanzania, Brazil, Mexico, Colombia, Philippines, Indonesia, South Africa, USA, UK, Germany, Australia

**Request:**

```bash
curl https://intelligence.untitledfinancial.com/v1/intelligence/gender-risk \
  -H "X-API-Key: your-key"
```

**Response (abbreviated):**

```json
{
  "globalSummary": {
    "avgGBVRiskScore": 58,
    "avgOpportunityScore": 44,
    "countriesAtCritical": 4,
    "countriesWithStrongOpportunity": 3,
    "gdpDragEstimateGlobal": "2.4% of GDP (1.9–3.2% range)",
    "economicStressFeedbackRisk": "ELEVATED",
    "regime": "HIGH_RISK"
  },
  "countryProfiles": [
    {
      "iso3": "ETH",
      "name": "Ethiopia",
      "region": "Sub-Saharan Africa",
      "incomeGroup": "low",
      "ipvPrevalence": 37.0,
      "womenLawIndex": 51,
      "femaleLFPR": 72.4,
      "maleLFPR": 88.1,
      "lfprGenderGap": 15.7,
      "gbvRiskScore": 78.2,
      "opportunityScore": 31.4,
      "riskStatus": "CRITICAL",
      "opportunityStatus": "LIMITED",
      "estimatedGDPDragPct": 3.1,
      "primaryTransmissions": ["productivity_loss", "healthcare_fiscal_drag", "legal_discrimination"],
      "opportunityDrivers": ["emerging_market_growth_leverage", "reform_upside_potential"]
    }
  ],
  "financialCorrelations": {
    "labourSuppression": {
      "score": 62,
      "mechanism": "Gender-based violence suppresses female labour force participation...",
      "gdpImpactPct": "1.6% estimated output gap from LFPR suppression"
    },
    "gdpDrag": {
      "globalEstimatePct": 2.4,
      "rangeMin": 1.3,
      "rangeMax": 3.7,
      "methodology": "UN Women / World Bank methodology: direct costs + indirect productivity effects"
    },
    "economicStressFeedback": {
      "usUnemploymentRate": 4.3,
      "usConsumerSentiment": 49.8,
      "feedbackRisk": "ELEVATED",
      "feedbackNarrative": "Current economic conditions elevate stress-driven domestic violence risk..."
    }
  },
  "opportunitySignals": {
    "topOpportunityCountries": [
      { "iso3": "DEU", "name": "Germany", "opportunityScore": 78.3, "drivers": ["strong_legal_framework", "high_female_labour_participation", "political_representation"] }
    ],
    "marketThesis": "Countries moving from CONSTRAINED to EMERGING opportunity status represent the highest-beta growth signal in gender economics..."
  },
  "synthesis": "Four-paragraph intelligence briefing...",
  "generatedAt": "2026-06-11T00:00:00.000Z"
}
```

**Risk score thresholds:** `CRITICAL` (≥ 75) → `HIGH` (≥ 60) → `ELEVATED` (≥ 45) → `BUILDING` (≥ 30) → `LOW`

**Opportunity score thresholds:** `STRONG` (≥ 75) → `EMERGING` (≥ 60) → `MODERATE` (≥ 45) → `LIMITED` (≥ 30) → `CONSTRAINED`

**Cache:** 12h — underlying data updates annually; US economic stress feeds are live.

---

## GET /v1/intelligence/shipping-stress — $0.25

Composite view of global freight market conditions across ocean, air, truck, and rail. Tracks energy-driven shipping costs and 8 key global trade routes with disruption status. Includes a `settlementRelevance` section mapping logistics conditions to cross-border payment corridor risk — invoice delay risk, trade finance stress, and affected corridors.

**Data sources:** FRED (Brent crude: DCOILBRENTEU) · EIA (US diesel: PET.EMD_EPD2D_PTE_NUS_DPG.W)

**Cache:** 4h

```json
{
  "generatedAt": "2026-06-11T12:00:00Z",
  "compositeScore": 58,
  "regime": "MODERATELY_STRESSED",
  "energyCost": { "brentUsd": 82.4, "dieselUsdPerGallon": 3.91, "signal": "ELEVATED" },
  "keyRoutes": [
    { "route": "Trans-Pacific (Asia→US West Coast)", "status": "DISRUPTED", "disruption": "Port congestion + labor action risk" },
    { "route": "Transatlantic (Europe→US East Coast)", "status": "NORMAL" }
  ],
  "freightModes": {
    "ocean": { "score": 62, "signal": "ELEVATED" },
    "air":   { "score": 44, "signal": "NORMAL" },
    "truck": { "score": 71, "signal": "STRESSED" }
  },
  "settlementRelevance": {
    "invoiceDelayRisk": "MODERATE",
    "tradeFinanceStress": "BUILDING",
    "affectedCorridors": ["USD/CNY", "USD/KRW", "EUR/USD goods-backed"]
  }
}
```

---

## GET /v1/intelligence/fx-settlement — $0.25

Live FX corridor risk assessment across 10 currency pairs with per-pair settlement advice, volatility proxy, and liquidity depth classification. Returns regional block rollup (G4, Americas, Asia-Pacific), overall risk regime, DXY position, and recommended actions for treasury teams.

**Data sources:** FRED spot rate series (10 pairs) · DTWEXBGS (DXY trade-weighted USD index)

**Cache:** 1h

```json
{
  "generatedAt": "2026-06-11T14:00:00Z",
  "overallRisk": "MODERATE",
  "dxy": { "value": 104.2, "signal": "STRONG_USD", "30dChange": "+1.8%" },
  "corridors": {
    "USD/EUR": { "spotRate": 0.924, "risk": "MODERATE", "advice": "Execute — within normal range", "volatilityProxy": "LOW" },
    "USD/JPY": { "spotRate": 157.4, "risk": "HIGH", "advice": "Delay if possible — intervention risk", "volatilityProxy": "ELEVATED" }
  },
  "bestCorridors": ["USD/CHF", "USD/EUR", "USD/GBP"],
  "worstCorridors": ["USD/JPY", "USD/BRL", "USD/CNY"],
  "regionalBlocks": {
    "G4": { "risk": "MODERATE", "summary": "EUR stable, JPY stressed, GBP normal, CHF strong" },
    "AsiaPacific": { "risk": "HIGH", "summary": "JPY intervention risk, CNY PBOC pressure" }
  },
  "recommendedActions": [
    "Prioritise EUR and CHF corridors this week",
    "Delay JPY settlements >$500K pending BOJ intervention signal"
  ]
}
```

---

## GET /v1/intelligence/transition-risk — $0.75

**Regime Transition Probabilities**

Synthesises seven lead signals into a current composite stress index and forward probability distributions over five regimes at 30, 60, and 90-day horizons. Each fresh call stores three predictions in the D1 prediction ledger and upserts the signal vector to Vectorize scenario memory. Returns the five most similar historical signal configurations from the Vectorize index.

**Lead signals:** climate · tectonic · water-risk · gender-risk · earth-systems · resonance · mycelium

**Five regimes:** `STABLE` · `ELEVATED` · `STRESSED` · `CRITICAL` · `CRISIS`

**Cache:** 1h

```json
{
  "generatedAt": "2026-06-13T14:00:00Z",
  "cacheHit": false,
  "currentScore": 55,
  "currentRegime": "STRESSED",
  "transitionSignal": "DETERIORATING",
  "amplification": 1.12,
  "signals": [
    { "name": "climate",      "score": 62, "weight": 0.18, "tier": "lead" },
    { "name": "tectonic",     "score": 100, "weight": 0.18, "tier": "lead" },
    { "name": "water-risk",   "score": 45, "weight": 0.15, "tier": "lead" },
    { "name": "gender-risk",  "score": 60, "weight": 0.12, "tier": "amplifier" },
    { "name": "earth-systems","score": 39, "weight": 0.14, "tier": "amplifier" },
    { "name": "resonance",    "score": 62, "weight": 0.12, "tier": "coincident" },
    { "name": "mycelium",     "score": 61, "weight": 0.11, "tier": "coincident" }
  ],
  "horizons": {
    "h30": {
      "stressIndex": 58,
      "mostLikely": "STRESSED",
      "confidence": 0.72,
      "probabilities": {
        "STABLE": 0.03,
        "ELEVATED": 0.11,
        "STRESSED": 0.49,
        "CRITICAL": 0.28,
        "CRISIS": 0.09
      }
    },
    "h60": { "stressIndex": 61, "mostLikely": "STRESSED", "confidence": 0.61, "probabilities": { "..." } },
    "h90": { "stressIndex": 63, "mostLikely": "CRITICAL", "confidence": 0.54, "probabilities": { "..." } }
  },
  "scenarioMemory": {
    "similarScenarios": [
      {
        "id": "scenario-1749823847123-a4b2c",
        "date": "2026-06-12",
        "similarity": 0.994,
        "regime": "STRESSED",
        "score": 53,
        "daysAgo": 1
      }
    ],
    "patternNote": "2 similar configurations found (avg similarity 97%). Most common precedent regime: STRESSED (2/2 cases).",
    "totalStored": 7,
    "precedentRegimes": { "STRESSED": 2 }
  }
}
```

See [Predictive Intelligence Layer](/protocol/predictive-intelligence) for methodology.

---

## GET /v1/intelligence/financed-emissions — $0.25

**PCAF Financed Emissions** — sector-average tCO2e estimate for a position in an Ethereum address or GLEIF LEI, following the PCAF (Partnership for Carbon Accounting Financials) Part A economic-activity-based approach. Issuers can also be identified by ISIN, CUSIP, FIGI or ticker on `/v1/intelligence/entity/financed-emissions`.

**Params:** `address` (required) · `amountUsd` (optional, defaults to a $1M reference exposure) · `sector` or `naics` (the sector; a 2–6 digit NAICS prefix) · `evicUsd` and `revenueUsd` (optional, together — switch to enterprise-value attribution)

**Factors.** Sector intensities come from the US EPA Supply Chain Greenhouse Gas Emission Factors (v1.3, kg CO2e per 2022 USD, converted to tCO2e per $M). A named sector is the median of its NAICS industries, and each response gives the low–high spread across those industries (`estimateRangeTCO2e`). The factors are cradle-to-gate (scope 1, 2 and upstream together) and describe US industries; they are applied to non-US issuers too.

**Stated in every response:** without `evicUsd` and `revenueUsd` the exposure stands in for the revenue-equivalent and `attributionBasis` is `EXPOSURE_AS_REVENUE_PROXY` (a screening figure); with both, attribution is exposure ÷ enterprise value (capped at 1) applied to revenue × sector intensity. Without a sector the all-industry median is used and `factorStatus` is `UNSPECIFIED_DEFAULT` with `confidence: "LOW"`; an unrecognised sector is flagged `UNRECOGNIZED_SECTOR_DEFAULTED`. **Electricity generation is not covered by the source**, so `utilities_power` returns no estimate (`factorStatus: "NOT_COVERED_BY_SOURCE"`) instead of a guess.

**Sectors:** `oil_gas` · `mining` · `chemicals` · `heavy_manufacturing` · `shipping_transport` · `agriculture` · `construction` · `light_manufacturing` · `healthcare` · `real_estate` · `retail_consumer` · `technology_software` · `financial_services` · `electronics_hardware` · `transport_equipment` · `utilities_power` (no estimate) · `general_unclassified`

```bash
curl "https://intelligence.untitledfinancial.com/v1/intelligence/financed-emissions?address=0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984&amountUsd=5000000&sector=oil_gas" \
  -H "X-API-Key: your-key"
```

```json
{
  "address": "0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984",
  "amountUsd": 5000000,
  "estimatedTCO2e": 1942.5,
  "estimateRangeTCO2e": { "low": 1350, "high": 2025 },
  "sectorFactor": 388.5,
  "factorStatus": "SOURCED",
  "sectorSource": "CALLER_PROVIDED",
  "sectorLabel": "Oil & Gas Extraction / Refining",
  "factorSource": { "dataset": "US EPA Supply Chain GHG Emission Factors for US Industries and Commodities", "version": "1.3.0", "priceBasis": "2022 USD, purchaser price, with margins" },
  "attributionBasis": "EXPOSURE_AS_REVENUE_PROXY",
  "attributionFactor": null,
  "confidence": "MEDIUM",
  "limitations": "Sector-average estimate, the weakest tier of PCAF data quality; not company-reported emissions and not audit-grade..."
}
```

---

## GET /v1/intelligence/taxonomy-alignment — $0.25

**EU Taxonomy Alignment** — coarse sector-to-objective classification against the EU Taxonomy, scoped deliberately to what DPX has real supporting data for.

**Params:** `address` (required) · `sector` (optional — same sector keys as financed-emissions, plus `renewable_energy`)

Only **Climate Change Mitigation** is classified with any confidence (via the same sector factors `energy-transition.ts`/`financed-emissions.ts` use); sectors outside the reference table return `NOT_ASSESSED` rather than a guessed classification. **DNSH (Do No Significant Harm) is an explicit, honest stub** — `dnshAssessed: false` always — because a real DNSH assessment needs facility-level technical screening data DPX doesn't have.

```bash
curl "https://intelligence.untitledfinancial.com/v1/intelligence/taxonomy-alignment?address=0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984&sector=renewable_energy" \
  -H "X-API-Key: your-key"
```

```json
{
  "generatedAt": "2026-10-07T00:00:00Z",
  "address": "0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984",
  "sector": "renewable_energy",
  "classification": "ENVIRONMENTALLY_SUSTAINABLE",
  "substantialContributionObjective": "Climate Change Mitigation",
  "dnshAssessed": false,
  "dnshNote": "Do No Significant Harm assessment requires facility-level EU Taxonomy technical screening criteria data DPX does not have today. Deliberately left unassessed rather than fabricated.",
  "natureCrossReference": { "biodiversitySensitive": false, "waterStressRelevant": false },
  "methodology": "Coarse sector-to-EU-Taxonomy-objective mapping, limited to Climate Change Mitigation...",
  "limitations": "Sector-level classification only — not a facility-level or activity-level EU Taxonomy assessment. DNSH not assessed (see dnshNote)."
}
```

---

## POST /v1/intelligence/tnfd-report — $1.00

**TNFD LEAP Report** — packages DPX's existing biodiversity, water-risk, and supply-chain signals into the four TNFD (Taskforce on Nature-related Financial Disclosures) LEAP phases — Locate, Evaluate, Assess, Prepare — for a named portfolio or sector. Same "package existing signals into a named disclosure framework" pattern [DPX-Commodity-Forecast's TCFD report](/api/commodity-forecast) already uses for physical climate risk; this is the nature-risk analogue.

**Body:** `{ sector?, portfolioName? }` — sector-specific nature-risk notes are only available for `agriculture`, `food`, `forestry`, `mining`, `pharmaceuticals`, `textiles`, `finance`; other sectors get the global narrative only.

This is a **macro/systemic pre-screening signal, not a facility- or holdings-level TNFD LEAP assessment** — DPX has no per-entity nature-dependency data source today. Stated in every response's `limitations` field, not just here.

```bash
curl -X POST https://intelligence.untitledfinancial.com/v1/intelligence/tnfd-report \
  -H "X-API-Key: your-key" -H "Content-Type: application/json" \
  -d '{"sector": "agriculture", "portfolioName": "Example Fund I"}'
```

```json
{
  "generatedAt": "2026-10-07T00:00:00Z",
  "portfolioName": "Example Fund I",
  "sector": "agriculture",
  "schema": "dpx-tnfd-leap/1.0",
  "framework": "TNFD (Taskforce on Nature-related Financial Disclosures) — LEAP Recommendations",
  "locate": {
    "narrative": "...",
    "biodiversitySensitiveRegions": ["..."],
    "waterStressedExposure": true,
    "supplyChainLanesAtRisk": ["..."]
  },
  "evaluate": {
    "globalBiodiversityIntegrityIndex": 58,
    "globalWaterStressIndex": 62,
    "overallTnfdRating": "ELEVATED",
    "sectorNatureRiskNote": "..."
  },
  "assess": { "materialityRating": "MEDIUM", "rationale": "..." },
  "prepare": {
    "disclosureReadiness": "...",
    "recommendedActions": ["..."]
  },
  "methodology": "Aggregates biodiversity.ts, water-risk.ts, and supply-chain.ts into the four TNFD LEAP phases...",
  "limitations": "This is a macro/systemic pre-screening signal, not a facility-level or holdings-level TNFD LEAP assessment..."
}
```

---

## GET /v1/intelligence/vol-positioning

Daily nowcast of the volatility and positioning state behind the concentration of AI-sector companies in equity indexes. Volatility and positioning are the core signal; no social or sentiment data is used.

**Price:** listed per call in the x402 manifest (`/.well-known/x402`).

**Parameters**

| Param | Description |
|---|---|
| `asOf` | Optional, `YYYY-MM-DD`. Replays the reading using only data that had been published by that date: market observations up to it, and positioning reports published by it. Earliest 2008-01-01; not in the future. |

**Inputs, all public and cited in every response**

| Input | Source |
|---|---|
| VIX, VXN, VIX3M | Cboe indexes via FRED (`VIXCLS`, `VXNCLS`, `VXVCLS`) |
| Positioning | CFTC Traders in Financial Futures, NASDAQ-100 Consolidated (CME contract `20974+`): leveraged-money and asset-manager long and short, open interest |

**Response (abridged), `?asOf=2026-11-03`**

```json
{
  "block": "daily",
  "replay": true,
  "asOf": "2026-11-03",
  "dataDate": "2026-11-03",
  "regime": "STRESSED",
  "regimeTriggers": ["VXN_TOP_DECILE"],
  "regimePeakLast5Sessions": "STRESSED",
  "volatility": {
    "vix": { "value": 20.83, "change1dPct": -1.5, "change5dPct": 18.9 },
    "vxn": { "value": 30.53, "percentile252": 95.8, "change5dPct": 22.6 },
    "techVolSpread": { "vxnMinusVix": 9.7, "zScore252": 1.49 },
    "termStructure": { "vix3m": 21.27, "vixOverVix3m": 0.979, "invertedFront": false }
  },
  "positioning": {
    "reportDate": "2026-10-27",
    "ageDays": 4,
    "freshness": 0.71,
    "leveragedFunds": { "netPctOI": -1.99, "percentile3y": 91.3, "change4wPctOI": 9.9 },
    "assetManagers": { "netPctOI": 23.56, "percentile3y": 31.7, "change4wPctOI": -1.37 },
    "flags": ["LEVERAGED_FUNDS_NET_TOP_DECILE_OF_3Y"]
  },
  "flags": ["LEVERAGED_FUNDS_NET_TOP_DECILE_OF_3Y", "POSITIONING_TOP_DECILE_INTO_ELEVATED_VOL"]
}
```

**Regime rules.** Fixed thresholds, returned in the response as `regimeRules`:

| Regime | Condition |
|---|---|
| `DISLOCATED` | VIX 1-day change ≥ +40%, or (VIX/VIX3M ≥ 1.0 and VXN percentile ≥ 90) |
| `STRESSED` | VXN percentile ≥ 90, or VIX 1-day change ≥ +25%, or VIX/VIX3M ≥ 1.0 |
| `ELEVATED` | VXN percentile ≥ 75, or VXN 5-day change ≥ +20%, or VXN-minus-VIX z-score ≥ 1.5 |
| `CALM` | none of the above |

The percentile is a mid-rank percentile over the trailing 252 sessions. `regimePeakLast5Sessions` and the `EASED_FROM_STRESS_WITHIN_5_SESSIONS` flag exist so that a one-day fall in volatility is not read as an all-clear.

**Extended volatility context** (`volatility.extended`): the Cboe SKEW index, VVIX, and the VIX9D, VIX, VIX3M and VIX6M curve with its shape (`INVERTED_FRONT`, `FLAT` or `CONTANGO`), each with its date. They are reported for context and do not enter the regime rules. If the Cboe files cannot be read, `extended.available` is false and the flag `EXTENDED_VOL_UNAVAILABLE` is set.

**Positioning flags** describe where a position sits in its own 3-year history (`..._TOP_DECILE_OF_3Y`, `..._BOTTOM_DECILE_OF_3Y`). They do not assert whether the group is net long or net short; read `netPctOI` for the sign. CFTC positions are weekly (Tuesday data, published the following Friday). `ageDays` is measured from publication, and `freshness` falls to zero at 14 days.

**Limits**

- The regime thresholds were set before any calibration and are not fitted to outcomes.
- Skew, VVIX and the VIX9D/3M/6M curve (`volatility.extended`) come from Cboe published index history and are context only; the regime rules do not use them. The VIX futures curve and single-name option skew are not included.
- The reading describes market state. It does not forecast a price or a drawdown.
- Index-level volatility is not specific to any one company.

---

## GET /v1/intelligence/minsky-regime

Classifies listed AI-infrastructure filers by debt-service capacity, using Minsky's financing framework, and separately by how each funds its capital buildout. Every figure is computed from the filer's SEC XBRL filings.

**Price:** listed per call in the x402 manifest.

**Parameters**

| Param | Description |
|---|---|
| `tickers` | Optional, comma-separated. Restricts the response to those members of the measured universe. |
| `events` | Optional, `1`. Includes the funding events ledger entries for each filer. |

**Debt-service class** (`class`), set by comparing trailing-12-month cash flow before debt service with trailing-12-month interest plus principal due in the next 12 months:

| Class | Meaning (Minsky term) |
|---|---|
| `COVERED` | Cash flow covers interest and principal due (hedge finance) |
| `PRINCIPAL_REFINANCING_DEPENDENT` | Covers interest but not principal; principal depends on refinancing (speculative finance) |
| `INTEREST_REFINANCING_DEPENDENT` | Does not cover interest; interest depends on new borrowing or capital (Ponzi finance) |
| `UNOBSERVABLE` | Required inputs not available |

Per-company output uses the neutral names above. Minsky's own terms appear only in the methodology and in sector-level aggregates, and no company is named under them.

**Investment funding** (`investmentFunding`), a second axis: `SELF_FUNDED` if capex plus debt service is covered by cash flow, `CASH_FUNDED` if the shortfall is covered by cash on hand, `EXTERNALLY_FUNDED` if it exceeds cash on hand. A filer can be `COVERED` on debt service and still be `EXTERNALLY_FUNDED` on its buildout. The funding gap is capex + interest + principal due − cash flow before debt service.

**Response sections**

| Field | Contents |
|---|---|
| `entities[]` | Per filer: `class`, `test`, `investmentFunding`, `metrics`, `ratios` (interest coverage, debt-service coverage, funding gap), `flags`, `inclusion` (`CORE` or `AUTO`), `fundingCommitments` |
| `aggregate` | Core universe only: debt share and entity count by class, capex observed, share of capex that is externally funded, external capital need |
| `extendedAggregate` | Core plus auto-screened members, reported separately |
| `methodology`, `limitations`, `sources` | Rules, known gaps and filing references |

**Universe.** `CORE` members are a fixed, human-maintained list. `AUTO` members enter through a weekly screen of SEC XBRL data (large capex or contracted backlog), then must pass a sector filter and a data-quality filter. `AUTO` means the screen passed; it does not mean the company's AI relevance has been verified. Promotion to `CORE` and rejection are manual. Private companies cannot be observed through this source.

**Data-quality rules.** A tag value older than the filer's reference period by more than 120 days (flows) or 200 days (balances) is treated as missing. When two tags report the same quantity, the freshest wins; a disagreement above 10% raises `DEBT_TAG_DISAGREEMENT`. Flow items are put on a trailing-12-month basis, and annualized values are labeled. Other flags: `CASH_INTEREST_UNAVAILABLE_USED_EXPENSE`, `GUARANTEE_TAG_PRESENT_NATURE_NOT_IDENTIFIED`, `THIN_DEBT_SERVICE_COVER` (a covered filer with debt-service coverage below 1.25x).

**Funding events.** Funding that closes after a filer's latest balance sheet adjusts the funding gap only if a reviewer has verified it against a primary source, it is closed, and it is dated after the balance-sheet date. Filings found by the nightly 8-K scan are listed with a citation but carry no amounts until reviewed. Undrawn committed amounts are shown separately, and guarantees are reported as contingent claims, not as funding.

**Limits.** Guarantees, related-party dealing and special-purpose-vehicle claims are mostly in filing text, not XBRL, and are not tested here. Lease liabilities are context only. Operating cash flow is as reported and may include customer prepayments. The measure understates system-wide dependence because private borrowers and off-balance-sheet claims are outside it.

---

## GET /v1/intelligence/supplier-exposure

Citation-backed read of a supplier's periodic filings: customer concentration, extended payment terms, and the future-commitments table.

**Price:** listed per call in the x402 manifest.

**Parameters**

| Param | Description |
|---|---|
| `ticker` | Optional. Default `NVDA`. The parsers are built and tested against NVIDIA's disclosure wording; other filers will mostly return nothing found. |

Reads the last three 10-K and 10-Q filings. Each parsed value carries the accession number, filing date, URL and the verbatim sentence it was read from.

| Field | Contents |
|---|---|
| `revenueConcentration` | Share of revenue from direct customers that each exceeded 10% |
| `receivableConcentration` | Share of accounts receivable held by the largest customers |
| `paymentTerms` | Extended payment terms where the filing states them, including the stated range |
| `commitments` | The commitments table (supply and capacity, cloud service agreements, data-center leases, equity investments, capex) with row and column totals cross-checked; `tableConsistent` reports the result |
| `trend` | The same series across the three filings |

An empty field means the value was not found in that filing; it is never assumed to be zero. "Direct customers" follows the filer's own definition (distributors, system builders and cloud providers) and is not a hyperscaler share.

---

## GET /v1/intelligence/counterparty-stress

A what-if on a filer's filed numbers: if one counterparty holding a share of its contracted backlog walks away, what happens to cash flow, debt-service coverage, debt-service class and the funding gap.

**Price:** listed per call in the x402 manifest.

**Parameters**

| Param | Description |
|---|---|
| `share` | Required, 0 to 1. Share of the filer's remaining performance obligations assumed to be tied to one counterparty. |
| `ticker` | Optional. Default `ORCL`. Any member of the measured universe. |
| `loss` | Optional, 0 to 1. Fraction of that counterparty's revenue lost. Default scenarios: 0.25, 0.5 and 1. |
| `margin` | Optional. Operating margin applied to lost revenue. Default: the filer's trailing operating margin. |
| `next12Pct` | Optional. Share of backlog recognized in the next 12 months. Default: the filer's own stated percentage, parsed from its filing text with citation. |
| `capexCut` | Optional. Fraction of capex assumed cut under stress. Default 0. |
| `label` | Optional. Free-text label echoed in the response. |

The share is the caller's assumption. Filings rarely name the counterparty behind a backlog, so no one can read the real share from public filings, and this endpoint never states any counterparty's actual share.

**Mechanics (also returned in `assumptions` and `notes`)**

- backlog at risk = share × remaining performance obligations
- lost next-12-month revenue = backlog at risk × next-12-month % × loss
- cash flow impact = −lost revenue × margin
- debt, interest and principal due are held fixed; capex is held fixed unless `capexCut` is set
- the debt-service class under stress uses the same rule as `minsky-regime`

The response gives a `base` case, one entry per loss scenario (`debtServiceCoverage`, `debtServiceClass`, `fundingGap`, `proportionalCapexAtRisk`), and `breakEven.shareAtFullLoss`, the backlog share at which debt-service coverage reaches 1.0x. `proportionalCapexAtRisk` allocates capex in proportion to backlog share; filers do not disclose which capex serves which customer. The output is not a forecast that any counterparty will fail.

---

## GET /v1/intelligence/loop-sustainability

How much of the AI buildout depends on capital that still has to be raised, and how much capital loops back inside the system, measured from filed numbers and verified funding events. It reports what filings let it observe and states what they do not.

**Price:** listed per call in the x402 manifest.

| Field | Contents |
|---|---|
| `gap` | Measured filers, externally funded filers, capex observed, share of capex that is externally funded, external capital need (also after verified funding), and the need as a share of revenue. From `minsky-regime`. |
| `backlog` | Contracted backlog, trailing-12-month revenue, backlog to revenue, and the share of backlog held by externally funded filers |
| `circularity` | From a supplier's own commitments table (NVIDIA by default): equity investments and cloud service agreements, each with the filing, accession number and URL. These are amounts committed toward the ecosystem that buys from the supplier; the filing does not say whether any of it returns as revenue. |
| `verifiedFunding` | Events a reviewer has verified against a primary source: count, capital, split by source (external market, inside the complex, unknown) and the inside-complex share. Not measured until events are entered. |
| `trend` | Change in external capital need against revenue, available once a stored snapshot at least 80 days old exists. Snapshots are stored about weekly. |
| `falsifiers` | For each reading, the condition that would count against it and its current status: `CONSISTENT`, `AGAINST` or `NOT_YET_TESTABLE` |
| `cannotObserve` | Who a filer's customers are, whether money paid out returns as revenue, and private companies except as verified funding events |

The endpoint is a measurement, not a prediction that any company or the system will fail.

---

## GET /v1/intelligence/ai-energy

Electricity demand tied to the AI buildout in three tiers that are reported separately and never combined.

**Price:** listed per call in the x402 manifest.

| Tier | Contents |
|---|---|
| `measured` | EIA retail electricity sales to the commercial sector (data centers are billed as commercial customers), for six states where data centers are concentrated (VA, TX, OH, GA, OR, AZ) against the US total: trailing-12-month growth for the group and for each state, the group's share of US sales, and the latest month. Monthly, about two months behind. The selection of states is an analyst choice. It does not isolate data centers: offices, retail and other commercial load are included. |
| `companyReported` | Electricity use each company publishes in its own report, with document, table, scope and URL: Meta (data centers), Microsoft (whole company, fiscal years ending June 30) and Google (data centers and offices). Definitions differ, so the series are not added together. Companies not listed were not checked. |
| `modeled` | Lawrence Berkeley National Laboratory, 2024 United States Data Center Energy Usage Report: 176 TWh in 2023 (4.4% of US electricity) and a 2028 scenario range of 325 to 580 TWh (6.7% to 12%). Projections, covering all data centers, not only AI. |

Company-reported and modeled values are static reference data read from the cited documents; they change when a new report is published. Grid-operator demand and large-load interconnection queues are not included.

---

## GET /v1/intelligence/ledger — $0.25

**Prediction Ledger**

Returns the current state of the self-scoring prediction ledger: total predictions stored, resolved vs pending, accuracy scores by horizon, regime accuracy, and recent prediction rows. Every fresh transition-risk call stores three predictions (h30 / h60 / h90); a nightly cron at 02:00 UTC resolves expired predictions against actual conditions and recalibrates probability outputs.

**Cache:** no-cache

```json
{
  "summary": {
    "totalPredictions": 24,
    "resolved": 6,
    "pending": 18,
    "avgBrierScore": 0.18,
    "byHorizon": {
      "h30": { "predictions": 8, "resolved": 2, "avgBrier": 0.14, "regimeAccuracy": 1.0 },
      "h60": { "predictions": 8, "resolved": 2, "avgBrier": 0.19, "regimeAccuracy": 0.5 },
      "h90": { "predictions": 8, "resolved": 2, "avgBrier": 0.21, "regimeAccuracy": 0.5 }
    }
  },
  "recent": [
    {
      "id": "pred-1749823847-h30",
      "source": "transition-risk",
      "horizon_days": 30,
      "predicted_regime": "STRESSED",
      "predicted_prob": 0.49,
      "current_regime": "STRESSED",
      "current_score": 55,
      "brier_score": null,
      "resolved": false,
      "created_at": "2026-06-13T14:00:00Z",
      "resolves_at": "2026-07-13T14:00:00Z"
    }
  ]
}
```

Lower accuracy scores indicate better calibration. Scores by horizon are returned in `byHorizon` — useful for understanding which time horizon the model is most confident about.

---

## GET /v1/intelligence/causal-graph — $0.50

**Causal Signal Graph**

Directed weighted graph of signal influence across 17 nodes and 4 tiers. Edge weights start from economic literature priors and calibrate toward empirically observed signal relationships as daily observations accumulate. Returns nodes, edges, dominant causal path, topology classification, and calibration phase.

**17 nodes across 4 tiers:**

| Tier | Nodes |
|---|---|
| Lead | `climate` · `water-risk` · `tectonic-structural` · `gender-risk` |
| Amplifier | `earth-systems` · `resonance` · `biodiversity` · `sovereign-debt` |
| Coincident | `mycelium` · `macro-stress` · `currency-stress` · `supply-chain` · `commodity` |
| Lagging | `energy-transition` · `instability` · `cascade` · `shipping-stress` |

**Cache:** 5 minutes

```json
{
  "nodes": [
    { "id": "climate", "tier": "lead", "label": "Climate & Environmental Stress" },
    { "id": "macro-stress", "tier": "coincident", "label": "Macro Credit Stress" }
  ],
  "edges": [
    {
      "from": "climate",
      "to": "water-risk",
      "weight": 0.85,
      "lagDays": 14,
      "observations": 7,
      "calibrationPhase": "PRIOR",
      "theoreticalWeight": 0.85,
      "empiricalCorrelation": null
    },
    {
      "from": "macro-stress",
      "to": "currency-stress",
      "weight": 0.80,
      "lagDays": 7,
      "observations": 7,
      "calibrationPhase": "PRIOR",
      "theoreticalWeight": 0.80,
      "empiricalCorrelation": null
    }
  ],
  "topology": {
    "phase": "PRIOR",
    "observations": 7,
    "dominantCausalPath": ["climate", "water-risk", "instability", "macro-stress", "currency-stress"],
    "dominantPathLength": 5,
    "mostInfluential": "climate",
    "highestWeightEdge": { "from": "tectonic-structural", "to": "instability", "weight": 0.90 },
    "description": "DISTRIBUTED — risk is distributed; no single node dominates"
  },
  "calibration": {
    "phase": "PRIOR",
    "observationCount": 7,
    "nextPhase": "BLENDING",
    "observationsToNextPhase": 3
  }
}
```

**Calibration phases:** `PRIOR` (< 10 observations) → `BLENDING` (10–50) → `EMPIRICAL` (50+)

See [Predictive Intelligence Layer](/protocol/predictive-intelligence) for full methodology.

---

## GET /v1/intelligence/48h-call — $0.50

Structured 48-hour macro forward view. Returns a regime assessment, top risks ranked by severity and timeframe, per-corridor settlement guidance, and a settlement recommendation (PROCEED / PROCEED_WITH_CAUTION / DELAY_24H / DELAY_48H). Synthesized from chaos-score, FX corridors, commodity heat-check, and transition-risk signals. Cached 4 hours.

```bash
curl -H "X-PAYMENT: $PAYMENT_TOKEN" \
  https://intelligence.untitledfinancial.com/v1/intelligence/48h-call
```

```json
{
  "regime": {
    "current": "STRESS",
    "score": 72,
    "chaosIndex": 0.68,
    "chaosLabel": "HIGH",
    "transitionSignal": "WATCH"
  },
  "topRisks": [
    {
      "category": "FX",
      "label": "USD/BRL corridor adverse",
      "severity": "HIGH",
      "timeframe": "24h",
      "detail": "BRL at 52-week low vs USD; corridor marked ADVERSE"
    }
  ],
  "corridorGuidance": {
    "favored": ["USD→EUR", "USD→SGD"],
    "caution": ["USD→MXN"],
    "avoid": ["USD→BRL", "USD→TRY"]
  },
  "settlementAdvice": "PROCEED_WITH_CAUTION",
  "settlementRationale": "Elevated chaos index with two ADVERSE corridors. Favored corridors remain liquid.",
  "narrative": "Global macro is in a stress regime driven by EM currency pressure and commodity volatility...",
  "dataQuality": "HIGH",
  "sources": ["chaos-score", "fx-corridors", "heat-check", "transition-risk"],
  "cacheHit": false,
  "cachedAt": "2026-07-05T14:00:00Z",
  "ttlSeconds": 14400
}
```

**Settlement advice values:**
- `PROCEED` — regime stable, all key corridors optimal
- `PROCEED_WITH_CAUTION` — elevated risk or some corridors degraded; check `corridorGuidance`
- `DELAY_24H` — significant stress; recheck in 24 hours
- `DELAY_48H` — severe regime or systemic signal active

---

## GET /v1/intelligence/composite — $1.00

DPX Composite Index — single 0–100 systemic risk score aggregated from 19 intelligence endpoints across financial, climate, economic, and structural domains. Includes 30/60/90-day prediction preview from DPX lead/lag signal architecture.

Output fields: `schemaVersion`, `dataQuality`, `compositeScore`, `regime`, `percentile`, `categories`, `signals`, `predictionPreview`, `topRisks`, `excluded`, `endpointCount`, `generatedAt`, `cacheHit`.

Quality contract: requires `compositeScore`, `dataQuality.liveSignals`; minimum completeness 0.8.

---

## GET /v1/intelligence/synthesis — $1.00

DPX Prediction Oracle — forward probability distributions at 30, 60, and 90-day horizons using only DPX's own oracle signals. Lead/lag signal architecture: climate, tectonic, water-risk, gender-risk as lead signals; resonance and mycelium as amplifiers. No external prediction markets used.

Output fields: `synthesisScore`, `dataQuality`, `currentRegime`, `momentumDirection`, `horizons`, `driverAnalysis`, `crossSignalCorrelations`, `synthesis`, `methodology`, `generatedAt`, `cacheHit`.

Quality contract: requires `synthesisScore`, `dataQuality.liveSignals`; minimum completeness 0.75.

---

## GET /v1/intelligence/political-risk — $0.50

Political risk intelligence — composite score across policy uncertainty (Baker-Bloom-Davis EPU), geopolitical risk (Caldara-Iacoviello GPR index), World Bank governance quality, electoral cycle risk, active sanctions regimes, and social cohesion stress. Settlement implications per corridor included.

Quality contract: requires `policyUncertainty.*`, `geopoliticalRisk.worldUncertainty`, `governanceQuality.*`; minimum completeness 0.75.

---

## GET /v1/intelligence/black-swan — $0.75

Framework for shocks with no historical precedent. Reads which path the market took after past shocks with similar features (fast recovery, prolonged drawdown, regime change), using measured 1929, 1987, 2000-02, 2001, 2007-09 and 2020 episodes, and reports sector behaviour in each, classes of action institutions weigh, the generic crisis sequence and live market tripwires. It does not forecast a shock or give advice.

---

## GET /v1/intelligence/ai-security-shock — $0.75

Scenario analysis of an equity sell-off after a state-linked compromise of the largest AI developers. Severity is anchored to the measured distribution of 20-session Nasdaq Composite returns; the index impact reflects the share of the index held by AI-led technology (techWeightPct, default 35). Returns the transmission channels the inputs activate, live tripwires on volatility, credit, rates and the dollar, a phase map from the first hours to 90 days, recovery signals, measured past episodes and an optional linear portfolio sensitivity. It does not forecast the event or give advice.

---

## GET /v1/intelligence/country-profile — $0.10

Country sustainability profile — country-level environmental, social and governance percentile scores for ~200 economies from World Bank data, with income-group-relative scores. Not a company score.

Output fields: `generatedAt`, `dataFetchedAt`, `country`, `scope`, `overall`, `overallIncomeGroup`, `pillars`, `indicators`, `missing`, `coverage`, `confidence`, `methodology`, `limitations`.

---

## GET /v1/intelligence/women-country — $0.10

Women's economic position by country — financial access, participation and leadership, and asset-ownership indicators from World Bank open data, with raw values, survey year, basis and percentile scores. No composite score. Not a company score.

Output fields: `generatedAt`, `dataFetchedAt`, `country`, `scope`, `pillars`, `indicators`, `accountOwnership`, `missing`, `notIntegrated`, `quality`, `confidence`, `methodology`, `limitations`.

See [Women and the economy](/api/women-and-economy/).

---

## GET /v1/intelligence/women-entity — $0.25

Entity gender evidence — company-reported UK statutory gender pay gap records (the issuer and its UK employing subsidiaries) and Australian Workplace Gender Equality Agency workforce and governing body counts, each with scope, year and sources, plus country-level context. An evidence panel, not a rating.

Output fields: `entity`, `resolution`, `payGap`, `australia`, `boardGenderDiversity`, `jurisdictionContext`, `methodology`, `limitations`.

See [Women and the economy](/api/women-and-economy/).

---

## GET /v1/intelligence/sfdr-dashboard — $0.25

Output fields: `generatedAt`, `cacheHit`, `address`, `sfdrClassification`, `sfdrNote`, `esgFlags`, `pai`, `disclosureReadiness`, `csrdRelevance`, `methodology`, `limitations`.

---

## GET /v1/intelligence/entity/sfdr-dashboard — $0.25

SFDR PAI indicators for an issuer, as inputs to a fund-level Article 8/9 assessment, identified by isin=, cusip=, figi=, ticker=, cik= or lei= (institutional, no wallet).

---

## GET /v1/intelligence/entity/taxonomy-alignment — $0.25

EU Taxonomy alignment classification for an issuer identified by isin=, cusip=, figi=, ticker=, cik= or lei=; optional sector.

---

## GET /v1/intelligence/defi-glossary — $0.25

Output fields: `label`, `count`, `records`, `synthesis`, `generatedAt`, `cacheHit`, `source`, `disclaimer`.

---

## GET /v1/intelligence/defi-research — $0.25

Output fields: `label`, `count`, `records`, `synthesis`, `generatedAt`, `cacheHit`, `source`, `disclaimer`.

---

## GET /v1/intelligence/history — $0.10

---

## Free oracle feeds

Scalar integer feeds for on-chain consumption. No payment required. All values scaled ×100. Designed for Chainlink Functions, API3 dAPI, and smart contract integration.

```bash
GET /v1/oracle-feed              # list all feeds
GET /v1/oracle-feed/:slug        # get specific feed
```

| Slug | Description | Scale |
|---|---|---|
| `stability-score` | DPX stablecoin stability score (0–100) | ×100 |
| `earth-health-index` | Earth Health Index — planetary health (0–100) | ×100 |
| `co2-ppm` | Atmospheric CO₂ in parts per million | ×100 |
| `temperature-anomaly` | Global temperature anomaly vs pre-industrial (°C) | ×100 |
| `arctic-sea-ice` | Arctic September minimum sea ice extent (Mkm²) | ×100 |
| `macro-stress-index` | Credit regime stress index (0–100) | ×100 |
| `supply-chain-pressure` | NY Fed GSCPI z-score | ×100 |
| `renewable-share` | US renewable electricity generation share (%) | ×100 |
| `systemic-risk` | Cross-layer cascade risk score (0–100) | ×100 |
| `us-instability-score` | US structural instability composite (0–100) | ×100 |
| `fiscal-dominance-risk` | US fiscal dominance risk composite (0–100) | ×100 |

```bash
curl https://intelligence.untitledfinancial.com/v1/oracle-feed/systemic-risk
```

```json
{
  "feed": "systemic-risk",
  "value": 6700,
  "scale": 100,
  "unit": "risk×100",
  "signal": "ACTIVE_CASCADE",
  "asOf": "2026-05-15T10:00:00Z",
  "cacheHit": true
}
```

Response headers include `X-DPX-Feed-Value`, `X-DPX-Feed-Signal`, `X-DPX-Feed-Scale`, and `Cache-Control: public, max-age=3600` — readable directly by Chainlink Functions without JSON parsing.

---

## Free meta endpoints

| Endpoint | Description |
|---|---|
| `GET /health` | Worker liveness, KV status, endpoint index |
| `GET /.well-known/x402` | x402 payment discovery manifest |
| `GET /v1/intelligence/schema` | Machine-readable description of every endpoint: price, output fields, quality contract |
| `GET /v1/oracle-feed` | List all oracle feed slugs |
| `GET /openapi.yaml` | OpenAPI 3.1 specification |

---

## Endpoint schema and quality contract

`GET /v1/intelligence/schema` is free and needs no key. It returns, for every priced endpoint, the URL, per-call price, a description, the output fields captured from the live handler (name and JSON type), and its **quality contract** when it has one. It is built from the same tables the router enforces, so it cannot drift from what the endpoint does. A field with no known value is omitted, never guessed.

```json
{
  "schema": "dpx-intelligence-endpoints/1",
  "count": 45,
  "withQualityContract": 23,
  "conventions": { "quality": {...}, "headers": {...}, "refusal": {...} },
  "endpoints": [
    {
      "slug": "macro-stress",
      "url": "https://intelligence.untitledfinancial.com/v1/intelligence/macro-stress",
      "priceUsd": "0.15",
      "description": "...",
      "outputFields": { "...": "number" },
      "qualityContract": { "requiredFields": ["components.*.value"], "minimumCompleteness": 0.6 }
    }
  ]
}
```

A quality contract names the fields that must carry live data for a response to be worth paying for, and the minimum share that must be present. Responses from an endpoint with a contract include a `quality` object (`completeness`, `minimum`, `missing`, and `fallbacks` or `substitutes` when another provider answered) and an `X-DPX-Completeness` header. Below the minimum the endpoint answers `503 DATA_DEGRADED`: the payment is not settled, the result is not cached, and the same signed payment can be retried. Endpoints without a contract (`qualityContract: null`) return what they compute.

---

## Machine discovery

| URL | Format |
|---|---|
| `https://intelligence.untitledfinancial.com/openapi.yaml` | OpenAPI 3.1 |
| `https://intelligence.untitledfinancial.com/.well-known/x402` | x402 manifest |
| `https://intelligence.untitledfinancial.com/v1/intelligence/schema` | Endpoint schema and quality contracts |
| `https://intelligence.untitledfinancial.com/v1/oracle-feed` | Feed registry |
