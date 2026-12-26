# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T15:52:34.807324+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12710`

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

- `news_risk_high->unknown_24h` score `1072.8575` n `32` status `ready` deltaP `9.3588` edge `89.3424` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7793` n `74` status `ready` deltaP `-3.3581` edge `1.7816` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5406` n `32` status `ready` deltaP `42.2769` edge `0.1088` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.259` n `32` status `ready` deltaP `42.8076` edge `-0.0138` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6039` n `32` status `ready` deltaP `32.8964` edge `0.023` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7896` n `73` status `ready` deltaP `21.6818` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4207` n `73` status `ready` deltaP `16.2107` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_24h` score `0.1243` n `129` status `ready` deltaP `13.6082` edge `0.0324` maxDD `-1.2412`
- `market_context_high->metal_24h` score `0.0628` n `129` status `ready` deltaP `6.3735` edge `0.0622` maxDD `-3.6233`
- `market_context_high->equity_24h` score `-0.1743` n `129` status `ready` deltaP `9.3574` edge `0.3485` maxDD `-18.6585`
- `news_risk_high->index_1h` score `-0.2383` n `74` status `ready` deltaP `-0.3075` edge `-0.0013` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.271` n `74` status `ready` deltaP `5.102` edge `0.0298` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3189` n `132` status `ready` deltaP `4.7405` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4696` n `132` status `ready` deltaP `1.6376` edge `0.0009` maxDD `-0.762`
- `market_context_high->commodity_4h` score `-0.5195` n `129` status `ready` deltaP `9.9913` edge `-0.0023` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6395` n `74` status `ready` deltaP `2.2577` edge `-0.002` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.7332` n `129` status `ready` deltaP `0.2352` edge `0.0103` maxDD `-0.8031`
- `market_context_high->fx_1h` score `-0.7517` n `132` status `ready` deltaP `-1.3655` edge `-0.0024` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
