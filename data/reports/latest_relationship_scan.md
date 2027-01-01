# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T08:07:29.680513+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10752`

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

- `news_risk_high->unknown_24h` score `514.654` n `63` status `ready` deltaP `0.6944` edge `42.8832` maxDD `0.0`
- `risk_on_high->unknown_24h` score `507.8452` n `54` status `ready` deltaP `0.6944` edge `42.3158` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `507.8452` n `54` status `ready` deltaP `0.6944` edge `42.3158` maxDD `0.0`
- `market_context_high->unknown_24h` score `375.196` n `235` status `ready` deltaP `0.6944` edge `31.2617` maxDD `0.0`
- `risk_on_high->unknown_4h` score `174.5352` n `54` status `ready` deltaP `5.6402` edge `14.507` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `174.5352` n `54` status `ready` deltaP `5.6402` edge `14.507` maxDD `0.0`
- `market_context_high->unknown_4h` score `105.1532` n `235` status `ready` deltaP `1.3849` edge `8.7708` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `70.5697` n `63` status `ready` deltaP `2.4656` edge `5.8808` maxDD `-0.6475`
- `news_risk_high->unknown_1h` score `41.7294` n `63` status `ready` deltaP `-10.3959` edge `3.5693` maxDD `-0.8035`
- `risk_on_high->unknown_1h` score `36.2182` n `54` status `ready` deltaP `-6.6922` edge `3.0898` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.2182` n `54` status `ready` deltaP `-6.6922` edge `3.0898` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.4074` n `235` status `ready` deltaP `1.188` edge `2.4697` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `5.227` n `63` status `ready` deltaP `30.9276` edge `0.2955` maxDD `-1.9544`
- `news_risk_high->metal_24h` score `3.6151` n `63` status `ready` deltaP `35.8879` edge `0.1031` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.844` n `63` status `ready` deltaP `17.8049` edge `0.0131` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.3816` n `63` status `ready` deltaP `3.2198` edge `0.1089` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
