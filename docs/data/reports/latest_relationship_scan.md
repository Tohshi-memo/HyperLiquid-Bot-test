# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T14:52:31.560632+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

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

- `risk_on_high->unknown_24h` score `796.7759` n `54` status `ready` deltaP `3.2986` edge `66.376` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `796.7759` n `54` status `ready` deltaP `3.2986` edge `66.376` maxDD `0.0`
- `market_context_high->unknown_24h` score `612.7439` n `245` status `ready` deltaP `3.2986` edge `51.04` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.4431` n `54` status `ready` deltaP `3.6585` edge `19.6792` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.4431` n `54` status `ready` deltaP `3.6585` edge `19.6792` maxDD `0.0`
- `market_context_high->unknown_4h` score `149.6222` n `245` status `ready` deltaP `-0.4231` edge `12.4886` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `53.4239` n `33` status `ready` deltaP `3.6585` edge `4.4276` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.0687` n `54` status `ready` deltaP `-9.9856` edge `4.0993` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.0687` n `54` status `ready` deltaP `-9.9856` edge `4.0993` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.944` n `245` status `ready` deltaP `-2.0793` edge `3.0362` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.6147` n `54` status `ready` deltaP `66.8402` edge `0.1189` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6147` n `54` status `ready` deltaP `66.8402` edge `0.1189` maxDD `-0.0622`
- `news_risk_high->unknown_1h` score `5.4487` n `45` status `ready` deltaP `6.3107` edge `0.4171` maxDD `-0.0755`
- `news_risk_high->crypto_alt_4h` score `5.196` n `33` status `ready` deltaP `26.2149` edge `0.5238` maxDD `-1.26`
- `news_risk_high->crypto_major_4h` score `5.0155` n `33` status `ready` deltaP `16.9716` edge `0.3472` maxDD `-2.0574`
- `risk_on_high->fx_4h` score `1.6148` n `54` status `ready` deltaP `23.3514` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6148` n `54` status `ready` deltaP `23.3514` edge `0.015` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.4572` n `33` status `ready` deltaP `6.966` edge `0.2306` maxDD `-2.5514`
- `news_risk_high->metal_4h` score `1.1117` n `33` status `ready` deltaP `16.5143` edge `0.0101` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `0.93` n `45` status `ready` deltaP `4.2315` edge `0.1493` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
