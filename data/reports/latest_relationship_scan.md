# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T15:22:57.943465+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5640`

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

- `news_risk_high->unknown_4h` score `968.3289` n `39` status `ready` deltaP `8.9236` edge `80.6418` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `621.2149` n `36` status `ready` deltaP `3.6458` edge `51.7436` maxDD `0.0`
- `news_risk_high->unknown_24h` score `323.4514` n `39` status `ready` deltaP `-4.0465` edge `26.991` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `265.2337` n `36` status `ready` deltaP `5.9381` edge `22.0824` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.6967` n `39` status `ready` deltaP `9.7843` edge `4.1766` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2875` n `36` status `ready` deltaP `19.4444` edge `0.627` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.5773` n `36` status `ready` deltaP `12.3264` edge `0.4074` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.947` n `36` status `ready` deltaP `29.8736` edge `0.0675` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8899` n `36` status `ready` deltaP `20.3125` edge `0.1906` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7438` n `36` status `ready` deltaP `30.2083` edge `0.0518` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.6029` n `36` status `ready` deltaP `22.0486` edge `0.1076` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.7666` n `36` status `ready` deltaP `15.625` edge `0.0849` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3543` n `36` status `ready` deltaP `16.0679` edge `0.0275` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.2929` n `36` status `ready` deltaP `10.3489` edge `0.0709` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2619` n `39` status `ready` deltaP `19.051` edge `0.0123` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9015` n `39` status `ready` deltaP `15.8771` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8148` n `39` status `ready` deltaP `21.1939` edge `-0.0106` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.2734` n `36` status `ready` deltaP `-9.3666` edge `0.1711` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2732` n `39` status `ready` deltaP `8.8247` edge `0.0019` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `-0.014` n `39` status `ready` deltaP `5.6481` edge `-0.0063` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
