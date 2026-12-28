# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T11:07:42.140542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11806`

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

- `news_risk_high->unknown_24h` score `629.0672` n `74` status `ready` deltaP `2.0797` edge `52.4084` maxDD `0.0`
- `market_context_high->unknown_24h` score `574.8396` n `126` status `ready` deltaP `1.286` edge `47.8991` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `141.2673` n `58` status `ready` deltaP `10.0457` edge `11.7053` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `141.2673` n `58` status `ready` deltaP `10.0457` edge `11.7053` maxDD `0.0`
- `market_context_high->unknown_4h` score `47.9714` n `206` status `ready` deltaP `5.6768` edge `3.9687` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.0373` n `74` status `ready` deltaP `18.5795` edge `0.0058` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7259` n `74` status `ready` deltaP `22.1532` edge `-0.0461` maxDD `-0.2877`
- `news_risk_high->unknown_1h` score `0.5956` n `74` status `ready` deltaP `-5.3042` edge `0.1126` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `0.484` n `74` status `ready` deltaP `14.7702` edge `-0.0002` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4796` n `74` status `ready` deltaP `9.7629` edge `0.0007` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1594` n `74` status `ready` deltaP `6.6192` edge `-0.0001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1939` n `217` status `ready` deltaP `7.2808` edge `-0.0001` maxDD `-0.8642`
- `news_risk_high->commodity_24h` score `-0.2174` n `74` status `ready` deltaP `11.2511` edge `0.1254` maxDD `-3.596`
- `risk_on_high->fx_1h` score `-0.2402` n `58` status `ready` deltaP `2.4004` edge `0.0006` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2402` n `58` status `ready` deltaP `2.4004` edge `0.0006` maxDD `-0.1253`
- `market_context_high->fx_24h` score `-0.2861` n `126` status `ready` deltaP `9.693` edge `0.0163` maxDD `-1.0474`
- `news_risk_high->crypto_alt_1h` score `-0.2983` n `74` status `ready` deltaP `4.8026` edge `0.0283` maxDD `-3.8849`
- `market_context_high->fx_1h` score `-0.3076` n `217` status `ready` deltaP `3.7908` edge `-0.0003` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
