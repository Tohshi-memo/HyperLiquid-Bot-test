# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T00:07:42.693142+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11093`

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

- `news_risk_high->unknown_24h` score `722.0605` n `46` status `ready` deltaP `3.6458` edge `60.1474` maxDD `0.0`
- `risk_on_high->unknown_24h` score `656.0593` n `54` status `ready` deltaP `3.6458` edge `54.6473` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `656.0593` n `54` status `ready` deltaP `3.6458` edge `54.6473` maxDD `0.0`
- `market_context_high->unknown_24h` score `523.4101` n `235` status `ready` deltaP `3.6458` edge `43.5932` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.6472` n `54` status `ready` deltaP `5.6402` edge `19.183` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.6472` n `54` status `ready` deltaP `5.6402` edge `19.183` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8263` n `245` status `ready` deltaP `1.5586` edge `11.9924` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `60.1704` n `53` status `ready` deltaP `5.6402` edge `4.9766` maxDD `0.0`
- `risk_on_high->unknown_1h` score `47.7792` n `54` status `ready` deltaP `-7.7401` edge `4.0602` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7792` n `54` status `ready` deltaP `-7.7401` edge `4.0602` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `45.8291` n `53` status `ready` deltaP `-4.3159` edge `3.8694` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `35.6545` n `245` status `ready` deltaP `0.1662` edge `2.9971` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.0212` n `46` status `ready` deltaP `48.0828` edge `0.4411` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.488` n `54` status `ready` deltaP `65.4513` edge `0.1176` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.488` n `54` status `ready` deltaP `65.4513` edge `0.1176` maxDD `-0.0622`
- `news_risk_high->crypto_major_24h` score `6.0992` n `46` status `ready` deltaP `23.5583` edge `0.9092` maxDD `-18.0774`
- `news_risk_high->metal_24h` score `5.3149` n `46` status `ready` deltaP `43.3876` edge `0.1718` maxDD `-0.1182`
- `risk_on_high->fx_4h` score `1.4041` n `54` status `ready` deltaP `20.9124` edge `0.0137` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4041` n `54` status `ready` deltaP `20.9124` edge `0.0137` maxDD `-0.2218`
- `news_risk_high->index_24h` score `1.189` n `46` status `ready` deltaP `21.5278` edge `0.0295` maxDD `-1.2479`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
