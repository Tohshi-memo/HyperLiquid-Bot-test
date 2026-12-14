# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T02:22:27.335066+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `721.1172` n `39` status `ready` deltaP `-0.2228` edge `60.1018` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `552.2836` n `52` status `ready` deltaP `3.125` edge `46.0028` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.4767` n `57` status `ready` deltaP `5.7151` edge `18.1788` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `72.0225` n `57` status `ready` deltaP `3.9947` edge `5.9823` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6871` n `52` status `ready` deltaP `29.5139` edge `1.1105` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4806` n `52` status `ready` deltaP `32.9193` edge `1.0133` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.4463` n `52` status `ready` deltaP `13.5149` edge `0.6104` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2043` n `57` status `ready` deltaP `13.765` edge `0.2617` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.784` n `52` status `ready` deltaP `19.2174` edge `0.1509` maxDD `-1.0949`
- `market_context_high->crypto_major_4h` score `2.2218` n `57` status `ready` deltaP `8.2745` edge `0.4952` maxDD `-13.5743`
- `market_context_high->index_24h` score `2.1584` n `52` status `ready` deltaP `19.8451` edge `0.0863` maxDD `-0.432`
- `market_context_high->metal_4h` score `1.654` n `57` status `ready` deltaP `15.7521` edge `0.0576` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5643` n `39` status `ready` deltaP `20.8803` edge `0.0253` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5527` n `57` status `ready` deltaP `12.9425` edge `0.0857` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4185` n `57` status `ready` deltaP `19.7208` edge `0.0179` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1945` n `39` status `ready` deltaP `19.0627` edge `0.0592` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0852` n `52` status `ready` deltaP `23.117` edge `0.0222` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8456` n `39` status `ready` deltaP `15.2674` edge `0.0033` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.7058` n `57` status `ready` deltaP `4.0446` edge `0.1314` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4488` n `57` status `ready` deltaP `14.2242` edge `0.0023` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
