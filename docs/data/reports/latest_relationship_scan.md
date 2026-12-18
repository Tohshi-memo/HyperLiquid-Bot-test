# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T05:07:29.144766+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6119`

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

- `news_risk_high->unknown_4h` score `936.4046` n `39` status `ready` deltaP `5.5699` edge `78.0038` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `615.7302` n `31` status `ready` deltaP `3.4722` edge `51.2877` maxDD `0.0`
- `news_risk_high->unknown_24h` score `566.7711` n `39` status `ready` deltaP `-4.2201` edge `47.2688` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `228.1912` n `36` status `ready` deltaP `4.1417` edge `19.0075` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `13.6542` n `39` status `ready` deltaP `7.9879` edge `1.1017` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.6159` n `31` status `ready` deltaP `19.5788` edge `0.7368` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.6779` n `31` status `ready` deltaP `15.7594` edge `0.5297` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.4121` n `31` status `ready` deltaP `35.8087` edge `0.2221` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8535` n `36` status `ready` deltaP `29.1251` edge `0.0647` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.7327` n `31` status `ready` deltaP `22.4855` edge `0.1196` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.5242` n `31` status `ready` deltaP `18.246` edge `0.1739` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3692` n `31` status `ready` deltaP `27.5202` edge `0.0385` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4947` n `36` status `ready` deltaP `11.416` edge `0.0806` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.455` n `36` status `ready` deltaP `16.6667` edge `0.0319` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `1.1681` n `39` status `ready` deltaP `22.4092` edge `0.0266` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.901` n `39` status `ready` deltaP `16.4595` edge `-0.0005` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2109` n `39` status `ready` deltaP `8.0762` edge `-0.0011` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1172` n `39` status `ready` deltaP `6.7152` edge `0.0034` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.0207` n `36` status `ready` deltaP `-10.4336` edge `0.1405` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
