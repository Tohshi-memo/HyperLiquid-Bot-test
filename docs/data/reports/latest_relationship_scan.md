# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T19:52:39.191027+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11284`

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

- `news_risk_high->unknown_24h` score `665.6531` n `51` status `ready` deltaP `3.2986` edge `55.4491` maxDD `0.0`
- `risk_on_high->unknown_24h` score `616.0871` n `54` status `ready` deltaP `3.2986` edge `51.3186` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `616.0871` n `54` status `ready` deltaP `3.2986` edge `51.3186` maxDD `0.0`
- `market_context_high->unknown_24h` score `483.4379` n `235` status `ready` deltaP `3.2986` edge `40.2645` maxDD `0.0`
- `risk_on_high->unknown_4h` score `188.0868` n `54` status `ready` deltaP `5.6402` edge `15.6363` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `188.0868` n `54` status `ready` deltaP `5.6402` edge `15.6363` maxDD `0.0`
- `news_risk_high->unknown_4h` score `121.5012` n `58` status `ready` deltaP `5.6402` edge `10.0875` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.2659` n `245` status `ready` deltaP `1.5586` edge `8.4457` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.6752` n `58` status `ready` deltaP `-3.1644` edge `4.3489` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `35.7852` n `54` status `ready` deltaP `-7.8898` edge `3.0617` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `35.7852` n `54` status `ready` deltaP `-7.8898` edge `3.0617` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `23.6605` n `245` status `ready` deltaP `0.0165` edge `1.9986` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2395` n `51` status `ready` deltaP `44.9857` edge `0.3966` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4657` n `54` status `ready` deltaP `65.2777` edge `0.1169` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4657` n `54` status `ready` deltaP `65.2777` edge `0.1169` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9681` n `51` status `ready` deltaP `34.4362` edge `0.1422` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.0376` n `51` status `ready` deltaP `17.4326` edge `0.6765` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2324` n `54` status `ready` deltaP `18.9307` edge `0.0126` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2324` n `54` status `ready` deltaP `18.9307` edge `0.0126` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8077` n `58` status `ready` deltaP `11.9967` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
