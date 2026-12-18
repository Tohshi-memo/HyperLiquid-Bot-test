# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T23:22:29.739560+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5279`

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

- `news_risk_high->unknown_4h` score `956.1733` n `39` status `ready` deltaP `8.8983` edge `79.629` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `564.4049` n `36` status `ready` deltaP `6.0659` edge `46.9933` maxDD `0.0`
- `news_risk_high->unknown_24h` score `266.6414` n `39` status `ready` deltaP `-1.6264` edge `22.2407` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `258.0061` n `37` status `ready` deltaP `6.688` edge `21.4751` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `51.9027` n `39` status `ready` deltaP `10.0837` edge `4.2751` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.0087` n `36` status `ready` deltaP `18.1494` edge `0.6124` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.9024` n `36` status `ready` deltaP `16.0504` edge `0.493` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.666` n `37` status `ready` deltaP `27.9212` edge `0.0571` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.424` n `36` status `ready` deltaP `20.9175` edge `0.1044` maxDD `-1.6814`
- `market_context_high->index_24h` score `2.3682` n `36` status `ready` deltaP `26.4875` edge `0.0453` maxDD `-0.2963`
- `market_context_high->equity_24h` score `2.3541` n `36` status `ready` deltaP `20.0799` edge `0.1475` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `2.3321` n `36` status `ready` deltaP `20.2388` edge `0.0971` maxDD `-1.348`
- `market_context_high->commodity_1h` score `1.3856` n `37` status `ready` deltaP `16.5197` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2552` n `39` status `ready` deltaP `19.1313` edge `0.0112` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9925` n `36` status `ready` deltaP `7.8386` edge `0.0626` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.8312` n `39` status `ready` deltaP `14.8929` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6388` n `39` status `ready` deltaP `19.3841` edge `-0.0211` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.267` n `39` status `ready` deltaP `8.675` edge `0.0021` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `-0.2092` n `39` status `ready` deltaP `3.1378` edge `-0.0146` maxDD `-0.3182`
- `market_context_high->fx_24h` score `-0.2205` n `36` status `ready` deltaP `8.7666` edge `-0.0178` maxDD `-1.1797`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
