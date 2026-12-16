# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T13:22:26.502850+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8788`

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

- `news_risk_high->unknown_4h` score `782.7653` n `39` status `ready` deltaP `2.9784` edge `65.2178` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `207.094` n `32` status `ready` deltaP `1.1415` edge `17.2694` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `76.8627` n `39` status `ready` deltaP `-2.8312` edge `6.4338` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7254` n `39` status `ready` deltaP `41.3328` edge `0.3565` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8924` n `32` status `ready` deltaP `27.1145` edge `0.0833` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0108` n `39` status `ready` deltaP `23.7766` edge `0.0432` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1962` n `39` status `ready` deltaP `19.2308` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0241` n `32` status `ready` deltaP `18.619` edge `0.0296` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.8694` n `39` status `ready` deltaP `15.5566` edge `0.0409` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4804` n `39` status `ready` deltaP `11.669` edge `0.0095` maxDD `-0.056`
- `market_context_high->equity_1h` score `-0.0462` n `32` status `ready` deltaP `0.7485` edge `0.0303` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.1792` n `32` status `ready` deltaP `2.6946` edge `0.0121` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.4323` n `39` status `ready` deltaP `-5.9804` edge `0.0072` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.4646` n `32` status `ready` deltaP `-1.0292` edge `0.0027` maxDD `-0.0993`
- `news_risk_high->crypto_major_4h` score `-0.4741` n `39` status `ready` deltaP `12.2303` edge `0.0348` maxDD `-10.1694`
- `news_risk_high->fx_1h` score `-0.6202` n `39` status `ready` deltaP `-6.2798` edge `0.001` maxDD `-0.0917`
- `market_context_high->crypto_major_1h` score `-0.6621` n `32` status `ready` deltaP `0.1497` edge `0.0117` maxDD `-2.4297`
- `news_risk_high->index_1h` score `-0.7261` n `39` status `ready` deltaP `-1.7504` edge `-0.0009` maxDD `-0.1687`
- `market_context_high->fx_1h` score `-1.1948` n `32` status `ready` deltaP `-6.6804` edge `-0.009` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.7216` n `39` status `ready` deltaP `-5.6618` edge `-0.0335` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
