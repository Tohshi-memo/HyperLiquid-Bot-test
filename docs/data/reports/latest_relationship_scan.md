# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T10:22:31.150712+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5570`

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

- `news_risk_high->unknown_4h` score `965.4096` n `39` status `ready` deltaP `6.3321` edge `80.4158` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `487.7641` n `31` status `ready` deltaP `3.6458` edge `40.6227` maxDD `0.0`
- `news_risk_high->unknown_24h` score `438.805` n `39` status `ready` deltaP `-4.0465` edge `36.6038` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.5434` n `36` status `ready` deltaP `5.3393` edge `21.3622` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `42.0064` n `39` status `ready` deltaP `9.1855` edge `3.4564` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.4995` n `31` status `ready` deltaP `19.5788` edge `0.7271` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.5368` n `31` status `ready` deltaP `18.7108` edge `0.5816` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0747` n `31` status `ready` deltaP `35.4615` edge `0.1963` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1307` n `31` status `ready` deltaP `25.0896` edge `0.1354` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `3.019` n `36` status `ready` deltaP `30.0233` edge `0.0725` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7834` n `31` status `ready` deltaP `18.246` edge `0.1955` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4016` n `31` status `ready` deltaP `27.5202` edge `0.0412` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4865` n `36` status `ready` deltaP `11.5684` edge `0.0789` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4717` n `36` status `ready` deltaP `16.9661` edge `0.0313` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2859` n `39` status `ready` deltaP `19.051` edge `0.0143` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0475` n `39` status `ready` deltaP `17.4015` edge `0.0059` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9488` n `39` status `ready` deltaP `22.062` edge `0.0008` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.3964` n `36` status `ready` deltaP `-8.7568` edge `0.1828` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.3348` n `39` status `ready` deltaP `9.7229` edge `0.0038` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1119` n `39` status `ready` deltaP `6.8676` edge `0.0017` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
