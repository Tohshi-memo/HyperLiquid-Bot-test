# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T08:37:52.776769+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3797`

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

- `news_risk_high->unknown_4h` score `933.7152` n `39` status `ready` deltaP `7.2467` edge `77.7685` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `484.6829` n `36` status `ready` deltaP `6.0659` edge `40.3498` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.1405` n `37` status `ready` deltaP `6.688` edge `21.2363` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `186.9194` n `39` status `ready` deltaP `-1.6264` edge `15.5972` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.0371` n `39` status `ready` deltaP `10.0837` edge `4.0363` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.5443` n `36` status `ready` deltaP `16.0697` edge `0.4209` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `2.7673` n `36` status `ready` deltaP `15.8771` edge `0.2329` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.7049` n `36` status `ready` deltaP `23.8783` edge `0.1039` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.5174` n `36` status `ready` deltaP `22.1307` edge `0.1041` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2932` n `37` status `ready` deltaP `25.6757` edge `0.041` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.9074` n `36` status `ready` deltaP `23.368` edge `0.0277` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.2946` n `37` status `ready` deltaP `15.4718` edge `0.0265` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0222` n `39` status `ready` deltaP `16.4595` edge `0.0096` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9075` n `37` status `ready` deltaP `7.1729` edge `0.0601` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8811` n `39` status `ready` deltaP `23.0236` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7198` n `39` status `ready` deltaP `13.5906` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2094` n `39` status `ready` deltaP `7.6271` edge `0.0017` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1069` n `36` status `ready` deltaP `10.8463` edge `-0.0171` maxDD `-1.1797`
- `market_context_high->equity_24h` score `-0.1138` n `36` status `ready` deltaP `19.9066` edge `-0.057` maxDD `-5.1486`
- `news_risk_high->commodity_4h` score `-0.1588` n `39` status `ready` deltaP `4.1237` edge `-0.0147` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
