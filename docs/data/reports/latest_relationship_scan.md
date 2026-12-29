# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T03:52:49.158271+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12638`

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

- `market_context_high->unknown_24h` score `510.5311` n `187` status `ready` deltaP `0.8636` edge `42.5385` maxDD `0.0`
- `news_risk_high->unknown_24h` score `455.8723` n `74` status `ready` deltaP `0.8636` edge `37.9836` maxDD `0.0`
- `risk_on_high->unknown_24h` score `364.8775` n `58` status `ready` deltaP `0.8636` edge `30.4007` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `364.8775` n `58` status `ready` deltaP `0.8636` edge `30.4007` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.245` n `233` status `ready` deltaP `6.6122` edge `11.0686` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.7789` n `58` status `ready` deltaP `10.0457` edge `8.1646` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.7789` n `58` status `ready` deltaP `10.0457` edge `8.1646` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8939` n `74` status `ready` deltaP `-6.076` edge `0.8926` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0217` n `58` status `ready` deltaP `34.045` edge `0.046` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0217` n `58` status `ready` deltaP `34.045` edge `0.046` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6048` n `74` status `ready` deltaP `22.5785` edge `0.2835` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.7013` n `74` status `ready` deltaP `20.8257` edge `-0.0393` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.6788` n `74` status `ready` deltaP `15.6876` edge `-0.0048` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6785` n `74` status `ready` deltaP `16.9011` edge `0.0018` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6364` n `74` status `ready` deltaP `11.6329` edge `0.0013` maxDD `-0.0655`
- `market_context_high->fx_24h` score `0.6182` n `187` status `ready` deltaP `19.376` edge `0.0271` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1661` n `58` status `ready` deltaP `11.0297` edge `0.0012` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1661` n `58` status `ready` deltaP `11.0297` edge `0.0012` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0555` n `74` status `ready` deltaP `5.0559` edge `-0.003` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1383` n `58` status `ready` deltaP `4.2704` edge `0.0012` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
