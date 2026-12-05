# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T09:07:25.874308+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6678`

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

- `market_context_high->unknown_4h` score `567.6635` n `78` status `ready` deltaP `2.5289` edge `47.2951` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `39.0347` n `78` status `ready` deltaP `41.8136` edge `3.2796` maxDD `-19.1042`
- `market_context_high->crypto_major_4h` score `17.0103` n `78` status `ready` deltaP `39.1807` edge `1.2366` maxDD `-4.7555`
- `market_context_high->equity_24h` score `16.3971` n `78` status `ready` deltaP `24.3857` edge `1.2235` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `15.1024` n `78` status `ready` deltaP `35.9909` edge `2.3339` maxDD `-44.3438`
- `market_context_high->commodity_24h` score `7.307` n `78` status `ready` deltaP `41.5598` edge `0.4242` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.9963` n `78` status `ready` deltaP `21.4822` edge `0.819` maxDD `-18.4`
- `market_context_high->index_24h` score `4.2396` n `78` status `ready` deltaP `29.3403` edge `0.1577` maxDD `0.0`
- `market_context_high->equity_4h` score `2.5592` n `78` status `ready` deltaP `13.5632` edge `0.2313` maxDD `-3.0096`
- `market_context_high->crypto_major_1h` score `0.9784` n `78` status `ready` deltaP `7.8036` edge `0.2075` maxDD `-8.0604`
- `market_context_high->fx_1h` score `0.6737` n `78` status `ready` deltaP `12.4175` edge `0.0017` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.3964` n `78` status `ready` deltaP `6.5822` edge `0.0654` maxDD `-1.0997`
- `market_context_high->index_4h` score `0.166` n `78` status `ready` deltaP `3.5217` edge `0.0347` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.0997` n `78` status `ready` deltaP `-0.8714` edge `0.152` maxDD `-8.0057`
- `market_context_high->commodity_1h` score `-0.0513` n `78` status `ready` deltaP `7.0743` edge `0.0024` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.1048` n `78` status `ready` deltaP `9.0291` edge `-0.0031` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.2848` n `78` status `ready` deltaP `0.9366` edge `0.0023` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5785` n `78` status `ready` deltaP `14.7436` edge `0.0332` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7667` n `78` status `ready` deltaP `-2.1418` edge `-0.0001` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.7313` n `78` status `ready` deltaP `-9.6384` edge `-0.0175` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
