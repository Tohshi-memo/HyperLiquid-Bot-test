# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T16:07:31.743999+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12460`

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

- `news_risk_high->unknown_24h` score `914.0893` n `74` status `ready` deltaP `6.0764` edge `76.1336` maxDD `0.0`
- `market_context_high->unknown_4h` score `28.5933` n `133` status `ready` deltaP `4.666` edge `2.3606` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.6422` n `60` status `ready` deltaP `24.4444` edge `0.7953` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.2303` n `60` status `ready` deltaP `33.6458` edge `0.62` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.8931` n `60` status `ready` deltaP `16.4931` edge `0.624` maxDD `-9.7624`
- `news_risk_high->unknown_1h` score `4.2241` n `74` status `ready` deltaP `-3.5078` edge `0.403` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0358` n `60` status `ready` deltaP `36.9444` edge `0.0472` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.794` n `60` status `ready` deltaP `17.5694` edge `0.1264` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7485` n `133` status `ready` deltaP `18.6021` edge `0.13` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.446` n `74` status `ready` deltaP `27.0739` edge `-0.0189` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.95` n `74` status `ready` deltaP `18.6429` edge `-0.0019` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8792` n `74` status `ready` deltaP `18.9601` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7479` n `74` status `ready` deltaP `12.9066` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6768` n `133` status `ready` deltaP `15.3001` edge `0.0169` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5764` n `133` status `ready` deltaP `12.0598` edge `0.0143` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5422` n `145` status `ready` deltaP `14.8968` edge `0.0079` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.2014` n `145` status `ready` deltaP `12.9403` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0371` n `74` status `ready` deltaP `4.6731` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.1118` n `133` status `ready` deltaP `6.4013` edge `0.076` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.1497` n `60` status `ready` deltaP `6.7708` edge `0.0071` maxDD `-1.0474`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
