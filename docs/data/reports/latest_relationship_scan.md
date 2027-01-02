# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T15:07:48.428445+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `risk_on_high->unknown_24h` score `796.7543` n `54` status `ready` deltaP `3.2986` edge `66.3742` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `796.7543` n `54` status `ready` deltaP `3.2986` edge `66.3742` maxDD `0.0`
- `market_context_high->unknown_24h` score `617.7479` n `244` status `ready` deltaP `3.2986` edge `51.457` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.2161` n `54` status `ready` deltaP `3.5061` edge `19.6613` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.2161` n `54` status `ready` deltaP `3.5061` edge `19.6613` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.3229` n `244` status `ready` deltaP `-0.1824` edge `12.6283` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.9752` n `54` status `ready` deltaP `-10.1353` edge `4.0925` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.9752` n `54` status `ready` deltaP `-10.1353` edge `4.0925` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `46.6305` n `34` status `ready` deltaP `3.5061` edge `3.8625` maxDD `0.0`
- `market_context_high->unknown_1h` score `36.445` n `244` status `ready` deltaP `-1.8627` edge `3.0765` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.6147` n `54` status `ready` deltaP `66.8402` edge `0.1189` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6147` n `54` status `ready` deltaP `66.8402` edge `0.1189` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `4.8578` n `34` status `ready` deltaP `23.9867` edge `0.4953` maxDD `-1.26`
- `news_risk_high->unknown_1h` score `4.2382` n `46` status `ready` deltaP `6.2093` edge `0.3169` maxDD `-0.0755`
- `news_risk_high->crypto_major_4h` score `2.7294` n `34` status `ready` deltaP `15.1632` edge `0.3095` maxDD `-3.1862`
- `risk_on_high->fx_4h` score `1.627` n `54` status `ready` deltaP `23.5038` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.627` n `54` status `ready` deltaP `23.5038` edge `0.015` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.54` n `34` status `ready` deltaP `8.2137` edge `0.2329` maxDD `-2.5514`
- `news_risk_high->metal_4h` score `0.9321` n `34` status `ready` deltaP `14.5535` edge `0.0082` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `0.7746` n `46` status `ready` deltaP `3.2218` edge `0.1386` maxDD `-2.1952`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
