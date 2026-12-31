# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T13:37:39.061329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12510`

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

- `news_risk_high->unknown_24h` score `411.2162` n `83` status `ready` deltaP `0.3472` edge `34.2657` maxDD `0.0`
- `risk_on_high->unknown_24h` score `410.4926` n `54` status `ready` deltaP `0.3472` edge `34.2054` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `410.4926` n `54` status `ready` deltaP `0.3472` edge `34.2054` maxDD `0.0`
- `market_context_high->unknown_24h` score `333.461` n `225` status `ready` deltaP `0.3472` edge `27.7861` maxDD `0.0`
- `risk_on_high->unknown_4h` score `171.8998` n `54` status `ready` deltaP `6.4024` edge `14.2823` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `171.8998` n `54` status `ready` deltaP `6.4024` edge `14.2823` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.0498` n `235` status `ready` deltaP `2.1471` edge `8.5071` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.7938` n `83` status `ready` deltaP `-6.5525` edge `4.5541` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.1329` n `54` status `ready` deltaP `-5.7939` edge `1.5767` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.1329` n `54` status `ready` deltaP `-5.7939` edge `1.5767` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.2057` n `235` status `ready` deltaP `2.0863` edge `0.9469` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.8947` n `54` status `ready` deltaP `59.8958` edge `0.1052` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.8947` n `54` status `ready` deltaP `59.8958` edge `0.1052` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.6853` n `83` status `ready` deltaP `37.9413` edge `0.1786` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `2.8511` n `83` status `ready` deltaP `3.9928` edge `0.2274` maxDD `-0.6475`
- `news_risk_high->equity_24h` score `1.5225` n `83` status `ready` deltaP `17.8903` edge `0.306` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.3708` n `83` status `ready` deltaP `24.2449` edge `0.2424` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.3251` n `54` status `ready` deltaP `20.1502` edge `0.0122` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3251` n `54` status `ready` deltaP `20.1502` edge `0.0122` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7857` n `83` status `ready` deltaP `16.6195` edge `-0.0011` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
