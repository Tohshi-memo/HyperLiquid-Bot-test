# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T04:52:26.981825+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11046`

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

- `news_risk_high->unknown_24h` score `875.9574` n `32` status `ready` deltaP `3.4722` edge `72.9733` maxDD `0.0`
- `risk_on_high->unknown_24h` score `693.5778` n `54` status `ready` deltaP `3.4722` edge `57.775` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `693.5778` n `54` status `ready` deltaP `3.4722` edge `57.775` maxDD `0.0`
- `market_context_high->unknown_24h` score `560.9286` n `235` status `ready` deltaP `3.4722` edge `46.7209` maxDD `0.0`
- `risk_on_high->unknown_4h` score `227.4376` n `54` status `ready` deltaP `5.0305` edge `18.9196` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `227.4376` n `54` status `ready` deltaP `5.0305` edge `18.9196` maxDD `0.0`
- `news_risk_high->unknown_4h` score `167.9548` n `39` status `ready` deltaP `5.0305` edge `13.9627` maxDD `0.0`
- `market_context_high->unknown_4h` score `140.6167` n `245` status `ready` deltaP `0.9489` edge `11.729` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.7236` n `39` status `ready` deltaP `-7.32` edge `7.0473` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.3224` n `54` status `ready` deltaP `-7.8898` edge `3.9398` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.3224` n `54` status `ready` deltaP `-7.8898` edge `3.9398` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.1977` n `245` status `ready` deltaP `0.0165` edge `2.8767` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.3646` n `32` status `ready` deltaP `53.9931` edge `1.8371` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.2206` n `32` status `ready` deltaP `21.7014` edge `1.2648` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.321` n `32` status `ready` deltaP `49.4792` edge `0.5401` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8117` n `39` status `ready` deltaP `31.8715` edge `0.4645` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.7986` n `32` status `ready` deltaP `54.6875` edge `0.2853` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6603` n `39` status `ready` deltaP `17.124` edge `0.4176` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
