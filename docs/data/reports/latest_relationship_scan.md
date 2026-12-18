# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T23:38:17.217288+00:00`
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

- `news_risk_high->unknown_4h` score `952.8973` n `39` status `ready` deltaP `8.8983` edge `79.356` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `562.5725` n `36` status `ready` deltaP `6.0659` edge `46.8406` maxDD `0.0`
- `news_risk_high->unknown_24h` score `264.809` n `39` status `ready` deltaP `-1.6264` edge `22.088` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `258.0337` n `37` status `ready` deltaP `6.8377` edge `21.4764` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `51.9303` n `39` status `ready` deltaP `10.2334` edge `4.2764` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.9301` n `36` status `ready` deltaP `17.9761` edge `0.607` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.8424` n `36` status `ready` deltaP `16.0504` edge `0.488` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.666` n `37` status `ready` deltaP `27.9212` edge `0.0571` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.4415` n `36` status `ready` deltaP `21.0908` edge `0.1047` maxDD `-1.6814`
- `market_context_high->index_24h` score `2.3483` n `36` status `ready` deltaP `26.3142` edge `0.0448` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.3321` n `36` status `ready` deltaP `20.2388` edge `0.0971` maxDD `-1.348`
- `market_context_high->equity_24h` score `2.273` n `36` status `ready` deltaP `19.9066` edge `0.1419` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3856` n `37` status `ready` deltaP `16.5197` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2552` n `39` status `ready` deltaP `19.1313` edge `0.0112` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9779` n `36` status `ready` deltaP `7.6864` edge `0.0624` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.8312` n `39` status `ready` deltaP `14.8929` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6388` n `39` status `ready` deltaP `19.3841` edge `-0.0211` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.267` n `39` status `ready` deltaP `8.675` edge `0.0021` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.2107` n `36` status `ready` deltaP `8.9399` edge `-0.0177` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.2187` n `39` status `ready` deltaP `2.9856` edge `-0.0148` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
