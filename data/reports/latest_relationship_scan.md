# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T20:22:27.253254+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12903`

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

- `news_risk_high->unknown_24h` score `863.3689` n `74` status `ready` deltaP `3.6458` edge `71.9231` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.7967` n `150` status `ready` deltaP `5.4329` edge `11.0391` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.7808` n `70` status `ready` deltaP `33.5764` edge `0.583` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `5.9899` n `70` status `ready` deltaP `24.3502` edge `0.5749` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `4.7455` n `70` status `ready` deltaP `17.1131` edge `0.4409` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0351` n `70` status `ready` deltaP `37.371` edge `0.0443` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6219` n `70` status `ready` deltaP `17.7133` edge `0.1111` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.35` n `150` status `ready` deltaP `15.6159` edge `0.1167` maxDD `-5.9976`
- `risk_on_high->metal_1h` score `1.2672` n `33` status `ready` deltaP `16.7393` edge `0.0082` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `1.2672` n `33` status `ready` deltaP `16.7393` edge `0.0082` maxDD `-0.1355`
- `news_risk_high->metal_24h` score `1.091` n `74` status `ready` deltaP `24.1225` edge `-0.0288` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.8759` n `150` status `ready` deltaP `17.3679` edge `0.0197` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.8684` n `74` status `ready` deltaP `17.7282` edge `-0.0026` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8622` n `74` status `ready` deltaP `18.8077` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.6082` n `162` status `ready` deltaP `15.6169` edge `0.0086` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.5266` n `150` status `ready` deltaP `11.6179` edge `0.0131` maxDD `-0.7333`
- `risk_on_high->commodity_1h` score `0.178` n `33` status `ready` deltaP `6.0062` edge `-0.0051` maxDD `-0.275`
- `risk_on_and_context->commodity_1h` score `0.178` n `33` status `ready` deltaP `6.0062` edge `-0.0051` maxDD `-0.275`
- `market_context_high->index_1h` score `0.1541` n `162` status `ready` deltaP `12.3642` edge `0.002` maxDD `-0.7271`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
