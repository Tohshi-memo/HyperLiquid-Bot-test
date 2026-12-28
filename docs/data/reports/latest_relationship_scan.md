# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T01:52:28.728721+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12243`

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

- `news_risk_high->unknown_24h` score `785.4984` n `74` status `ready` deltaP `2.4306` edge `65.442` maxDD `0.0`
- `risk_on_high->unknown_4h` score `309.035` n `43` status `ready` deltaP `11.4329` edge `25.6767` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `309.035` n `43` status `ready` deltaP `11.4329` edge `25.6767` maxDD `0.0`
- `market_context_high->unknown_24h` score `274.0973` n `89` status `ready` deltaP `1.307` edge `22.8371` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `124.1134` n `169` status `ready` deltaP `6.1075` edge `10.311` maxDD `-0.3812`
- `market_context_high->equity_24h` score `4.2909` n `89` status `ready` deltaP `24.3934` edge `0.4534` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.4249` n `74` status `ready` deltaP `-3.5078` edge `0.3364` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.0994` n `89` status `ready` deltaP `30.0601` edge `0.0359` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.0586` n `74` status `ready` deltaP `19.1002` edge `0.0041` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8543` n `89` status `ready` deltaP `11.7295` edge `0.067` maxDD `-2.587`
- `news_risk_high->metal_24h` score `0.7912` n `74` status `ready` deltaP `22.0392` edge `-0.0399` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6317` n `74` status `ready` deltaP `11.5593` edge `0.0014` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6005` n `74` status `ready` deltaP `15.9113` edge `0.0019` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.3955` n `43` status `ready` deltaP `14.8114` edge `0.0054` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3955` n `43` status `ready` deltaP `14.8114` edge `0.0054` maxDD `-0.2748`
- `market_context_high->crypto_major_24h` score `0.3275` n `89` status `ready` deltaP `7.9393` edge `0.1264` maxDD `-7.8299`
- `market_context_high->equity_4h` score `0.2557` n `169` status `ready` deltaP `10.8827` edge `0.0852` maxDD `-5.9976`
- `news_risk_high->metal_1h` score `0.1368` n `74` status `ready` deltaP `6.1701` edge `0.0` maxDD `-0.221`
- `market_context_high->index_4h` score `0.1126` n `169` status `ready` deltaP `9.6912` edge `0.0099` maxDD `-0.8058`
- `risk_on_high->fx_1h` score `0.0296` n `55` status `ready` deltaP `7.1121` edge `0.0036` maxDD `-0.1104`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
