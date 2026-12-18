# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T05:22:45.804117+00:00`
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

- `news_risk_high->unknown_4h` score `936.545` n `39` status `ready` deltaP `5.5699` edge `78.0155` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `615.0486` n `31` status `ready` deltaP `3.4722` edge `51.2309` maxDD `0.0`
- `news_risk_high->unknown_24h` score `566.0895` n `39` status `ready` deltaP `-4.2201` edge `47.212` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `228.958` n `36` status `ready` deltaP `4.2914` edge `19.0704` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `14.421` n `39` status `ready` deltaP `8.1376` edge `1.1646` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.6123` n `31` status `ready` deltaP `19.5788` edge `0.7365` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7134` n `31` status `ready` deltaP `15.933` edge `0.5315` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.3941` n `31` status `ready` deltaP `35.8087` edge `0.2206` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8547` n `36` status `ready` deltaP `29.1251` edge `0.0648` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.7447` n `31` status `ready` deltaP `22.4855` edge `0.1206` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.5326` n `31` status `ready` deltaP `18.246` edge `0.1746` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3692` n `31` status `ready` deltaP `27.5202` edge `0.0385` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4911` n `36` status `ready` deltaP `11.416` edge `0.0803` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4538` n `36` status `ready` deltaP `16.6667` edge `0.0318` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `1.1564` n `39` status `ready` deltaP `22.4092` edge `0.0251` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0743` n `39` status `ready` deltaP `17.7064` edge `0.0061` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9264` n `39` status `ready` deltaP `16.612` edge `0.0006` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2109` n `39` status `ready` deltaP `8.0762` edge `-0.0011` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1148` n `39` status `ready` deltaP `6.7152` edge `0.0031` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.0042` n `36` status `ready` deltaP `-10.2812` edge `0.1416` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
