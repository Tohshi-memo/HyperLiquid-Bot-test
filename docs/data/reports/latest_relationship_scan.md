# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T11:52:33.304136+00:00`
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

- `news_risk_high->unknown_4h` score `966.7606` n `39` status `ready` deltaP `7.0943` edge `80.5233` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `453.3121` n `31` status `ready` deltaP `3.6458` edge `37.7517` maxDD `0.0`
- `news_risk_high->unknown_24h` score `404.353` n `39` status `ready` deltaP `-4.0465` edge `33.7328` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.1549` n `36` status `ready` deltaP `5.6387` edge `21.9945` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.618` n `39` status `ready` deltaP `9.4849` edge `4.0887` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.3544` n `31` status `ready` deltaP `18.7108` edge `0.7208` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.8865` n `31` status `ready` deltaP `19.7524` edge `0.6038` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0387` n `31` status `ready` deltaP `35.4615` edge `0.1933` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1614` n `31` status `ready` deltaP `25.2633` edge `0.1368` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `3.0022` n `36` status `ready` deltaP `29.8736` edge `0.0721` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6807` n `31` status `ready` deltaP `18.0724` edge `0.1881` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3932` n `31` status `ready` deltaP `27.5202` edge `0.0405` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4601` n `36` status `ready` deltaP `11.5684` edge `0.0767` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4322` n `36` status `ready` deltaP `16.6667` edge `0.03` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2631` n `39` status `ready` deltaP `19.051` edge `0.0124` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9599` n `39` status `ready` deltaP `16.4869` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9254` n `39` status `ready` deltaP `22.062` edge `-0.0022` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3348` n `39` status `ready` deltaP `9.7229` edge `0.0038` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2513` n `36` status `ready` deltaP `-9.6715` edge `0.1703` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0947` n `39` status `ready` deltaP `6.8676` edge `-0.0005` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
