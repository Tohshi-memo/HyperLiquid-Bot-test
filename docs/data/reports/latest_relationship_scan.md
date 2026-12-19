# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T08:22:26.622468+00:00`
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

- `news_risk_high->unknown_4h` score `933.7296` n `39` status `ready` deltaP `7.2467` edge `77.7697` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `486.6533` n `36` status `ready` deltaP `6.0659` edge `40.514` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.1621` n `37` status `ready` deltaP `6.688` edge `21.2381` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `188.8898` n `39` status `ready` deltaP `-1.6264` edge `15.7614` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.0587` n `39` status `ready` deltaP `10.0837` edge `4.0381` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.6247` n `36` status `ready` deltaP `16.0697` edge `0.4276` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `2.8741` n `36` status `ready` deltaP `15.8771` edge `0.2418` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.7037` n `36` status `ready` deltaP `23.8783` edge `0.1038` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.5198` n `36` status `ready` deltaP `22.1307` edge `0.1043` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.3172` n `37` status `ready` deltaP `25.8254` edge `0.042` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.911` n `36` status `ready` deltaP `23.368` edge `0.028` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3066` n `37` status `ready` deltaP `15.6215` edge `0.0265` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0222` n `39` status `ready` deltaP `16.4595` edge `0.0096` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.893` n `37` status `ready` deltaP `7.0205` edge `0.0599` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8803` n `39` status `ready` deltaP `23.0236` edge `-0.0144` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7076` n `39` status `ready` deltaP `13.4381` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.218` n `39` status `ready` deltaP `7.7768` edge `0.0018` maxDD `-0.056`
- `market_context_high->equity_24h` score `-0.0562` n `36` status `ready` deltaP `19.9066` edge `-0.0522` maxDD `-5.1486`
- `market_context_high->fx_24h` score `-0.1159` n `36` status `ready` deltaP `10.673` edge `-0.0171` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1682` n `39` status `ready` deltaP `3.9713` edge `-0.0149` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
