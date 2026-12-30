# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T02:22:33.117012+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12734`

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

- `risk_on_high->unknown_24h` score `390.8901` n `54` status `ready` deltaP `0.8666` edge `32.5684` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `390.8901` n `54` status `ready` deltaP `0.8666` edge `32.5684` maxDD `0.0`
- `news_risk_high->unknown_24h` score `384.9825` n `74` status `ready` deltaP `0.8666` edge `32.0761` maxDD `0.0`
- `market_context_high->unknown_24h` score `362.8941` n `222` status `ready` deltaP `0.8666` edge `30.2354` maxDD `0.0`
- `risk_on_high->unknown_4h` score `139.4632` n `54` status `ready` deltaP `7.7744` edge `11.5701` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.4632` n `54` status `ready` deltaP `7.7744` edge `11.5701` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.9852` n `257` status `ready` deltaP `3.4942` edge `8.1594` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `17.0671` n `74` status `ready` deltaP `-6.8012` edge `1.4952` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0202` n `54` status `ready` deltaP `42.1047` edge `0.0676` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0202` n `54` status `ready` deltaP `42.1047` edge `0.0676` maxDD `-0.0622`
- `risk_on_high->unknown_1h` score `2.5109` n `54` status `ready` deltaP `-3.6981` edge `0.2609` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `2.5109` n `54` status `ready` deltaP `-3.6981` edge `0.2609` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.6096` n `74` status `ready` deltaP `25.1159` edge `0.2672` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.0721` n `74` status `ready` deltaP `23.8863` edge `-0.0288` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.06` n `54` status `ready` deltaP `17.4063` edge `0.0084` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.06` n `54` status `ready` deltaP `17.4063` edge `0.0084` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8754` n `74` status `ready` deltaP `18.8077` edge `0.0055` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8063` n `74` status `ready` deltaP `16.0514` edge `0.0034` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.712` n `74` status `ready` deltaP `12.4575` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1383` n `74` status `ready` deltaP `6.3198` edge `-0.0008` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
