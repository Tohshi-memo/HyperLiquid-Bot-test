# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T14:37:27.811156+00:00`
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

- `risk_on_high->unknown_24h` score `793.6079` n `54` status `ready` deltaP `3.2986` edge `66.112` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `793.6079` n `54` status `ready` deltaP `3.2986` edge `66.112` maxDD `0.0`
- `market_context_high->unknown_24h` score `609.5759` n `245` status `ready` deltaP `3.2986` edge `50.776` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.6351` n `54` status `ready` deltaP `3.6585` edge `19.6952` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.6351` n `54` status `ready` deltaP `3.6585` edge `19.6952` maxDD `0.0`
- `market_context_high->unknown_4h` score `149.8142` n `245` status `ready` deltaP `-0.4231` edge `12.5046` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `60.4643` n `32` status `ready` deltaP `3.6585` edge `5.0143` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.1575` n `54` status `ready` deltaP `-9.8359` edge `4.1057` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.1575` n `54` status `ready` deltaP `-9.8359` edge `4.1057` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.0328` n `245` status `ready` deltaP `-1.9296` edge `3.0426` maxDD `-1.1601`
- `news_risk_high->crypto_alt_4h` score `8.4232` n `32` status `ready` deltaP `28.5823` edge `0.5438` maxDD `-1.26`
- `news_risk_high->unknown_1h` score `6.8487` n `44` status `ready` deltaP `6.4099` edge `0.5331` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6135` n `54` status `ready` deltaP `66.8402` edge `0.1188` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6135` n `54` status `ready` deltaP `66.8402` edge `0.1188` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `5.5813` n `32` status `ready` deltaP `18.9024` edge `0.3733` maxDD `-1.403`
- `risk_on_high->fx_4h` score `1.6026` n `54` status `ready` deltaP `23.1989` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6026` n `54` status `ready` deltaP `23.1989` edge `0.015` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.3539` n `32` status `ready` deltaP `5.6402` edge `0.2262` maxDD `-2.5514`
- `news_risk_high->metal_4h` score `1.2868` n `32` status `ready` deltaP `18.5976` edge `0.0108` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `1.0469` n `44` status `ready` deltaP `5.294` edge `0.1572` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
