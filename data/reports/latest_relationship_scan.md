# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T14:52:33.172548+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `968.1509` n `39` status `ready` deltaP `8.6187` edge `80.629` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `632.7661` n `36` status `ready` deltaP `3.6458` edge `52.7062` maxDD `0.0`
- `news_risk_high->unknown_24h` score `335.0026` n `39` status `ready` deltaP `-4.0465` edge `27.9536` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `265.2025` n `36` status `ready` deltaP `5.9381` edge `22.0798` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.6655` n `39` status `ready` deltaP `9.7843` edge `4.174` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2316` n `36` status `ready` deltaP `19.2708` edge `0.6235` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.3647` n `36` status `ready` deltaP `11.9792` edge `0.392` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9506` n `36` status `ready` deltaP `29.8736` edge `0.0678` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8563` n `36` status `ready` deltaP `20.3125` edge `0.1878` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7414` n `36` status `ready` deltaP `30.2083` edge `0.0516` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.6288` n `36` status `ready` deltaP `22.2222` edge `0.1086` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.7136` n `36` status `ready` deltaP `15.2777` edge `0.0828` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3495` n `36` status `ready` deltaP `16.0679` edge `0.0271` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.2989` n `36` status `ready` deltaP `10.3489` edge `0.0714` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.239` n `39` status `ready` deltaP `18.8986` edge `0.0114` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8991` n `39` status `ready` deltaP `15.8771` edge `0.0037` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8316` n `39` status `ready` deltaP `21.3675` edge `-0.0096` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.2742` n `36` status `ready` deltaP `-9.3666` edge `0.1712` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2709` n `39` status `ready` deltaP `8.8247` edge `0.0016` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `-0.0101` n `39` status `ready` deltaP `5.6481` edge `-0.0058` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
