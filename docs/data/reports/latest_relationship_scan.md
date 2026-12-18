# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T07:22:31.374552+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6065`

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

- `news_risk_high->unknown_4h` score `962.5026` n `39` status `ready` deltaP `5.8748` edge `80.1766` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `550.101` n `31` status `ready` deltaP `3.4722` edge `45.8186` maxDD `0.0`
- `news_risk_high->unknown_24h` score `501.1419` n `39` status `ready` deltaP `-4.2201` edge `41.7997` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `245.6092` n `36` status `ready` deltaP `4.2914` edge `20.458` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `31.0722` n `39` status `ready` deltaP `8.1376` edge `2.5522` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5259` n `31` status `ready` deltaP `19.5788` edge `0.7293` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.9357` n `31` status `ready` deltaP `16.6274` edge `0.5454` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.2223` n `31` status `ready` deltaP `35.4615` edge `0.2086` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.9126` n `31` status `ready` deltaP `23.3535` edge `0.1288` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.79` n `36` status `ready` deltaP `28.8257` edge `0.0614` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6598` n `31` status `ready` deltaP `18.246` edge `0.1852` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3836` n `31` status `ready` deltaP `27.5202` edge `0.0397` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4719` n `36` status `ready` deltaP `11.416` edge `0.0787` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4059` n `36` status `ready` deltaP `16.2176` edge `0.0308` maxDD `-0.4077`
- `news_risk_high->fx_4h` score `1.1205` n `39` status `ready` deltaP `18.1637` edge `0.0069` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.12` n `39` status `ready` deltaP `17.8315` edge `0.0086` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `1.0448` n `39` status `ready` deltaP `22.062` edge `0.0131` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2468` n `39` status `ready` deltaP `8.5253` edge `0.0005` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2105` n `36` status `ready` deltaP `-9.0617` edge `0.161` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.1024` n `39` status `ready` deltaP `6.7152` edge `0.0015` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
