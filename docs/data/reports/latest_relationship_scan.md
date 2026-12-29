# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T06:07:34.744833+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12528`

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

- `market_context_high->unknown_24h` score `487.9663` n `196` status `ready` deltaP `0.8636` edge `40.6581` maxDD `0.0`
- `news_risk_high->unknown_24h` score `433.7323` n `74` status `ready` deltaP `0.8636` edge `36.1386` maxDD `0.0`
- `risk_on_high->unknown_24h` score `342.7375` n `58` status `ready` deltaP `0.8636` edge `28.5557` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `342.7375` n `58` status `ready` deltaP `0.8636` edge `28.5557` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.1036` n `233` status `ready` deltaP `6.7644` edge `11.0558` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.6374` n `58` status `ready` deltaP `10.1979` edge `8.1518` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.6374` n `58` status `ready` deltaP `10.1979` edge `8.1518` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8873` n `74` status `ready` deltaP `-5.903` edge `0.8909` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0716` n `58` status `ready` deltaP `34.5631` edge `0.0467` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0716` n `58` status `ready` deltaP `34.5631` edge `0.0467` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.794` n `74` status `ready` deltaP `24.1329` edge `0.2974` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.9666` edge `0.003` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6593` n `74` status `ready` deltaP `11.8587` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.514` n `74` status `ready` deltaP `14.3177` edge `-0.0094` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.5049` n `74` status `ready` deltaP `19.2713` edge `-0.0453` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.4397` n `196` status `ready` deltaP `17.5505` edge `0.0244` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2309` n `58` status `ready` deltaP `12.0952` edge `0.0024` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2309` n `58` status `ready` deltaP `12.0952` edge `0.0024` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0348` n `74` status `ready` deltaP `4.8228` edge `-0.0041` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1234` n `58` status `ready` deltaP `4.4962` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
