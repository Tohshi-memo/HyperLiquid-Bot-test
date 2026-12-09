# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T11:22:41.296184+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9301`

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

- `news_risk_high->crypto_major_24h` score `93.3132` n `50` status `ready` deltaP `57.4514` edge `7.5517` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.5792` n `50` status `ready` deltaP `48.0` edge `5.9239` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.3937` n `50` status `ready` deltaP `44.3472` edge `1.3377` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5189` n `50` status `ready` deltaP `33.4878` edge `1.129` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9068` n `50` status `ready` deltaP `32.439` edge `0.8556` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4194` n `50` status `ready` deltaP `40.5764` edge `0.3967` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9887` n `50` status `ready` deltaP `50.6806` edge `0.1754` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.6331` n `50` status `ready` deltaP `50.6042` edge `0.1363` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.4474` n `31` status `ready` deltaP `18.558` edge `0.3589` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.303` n `50` status `ready` deltaP `45.8902` edge `0.0769` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9901` n `50` status `ready` deltaP `12.0419` edge `0.2973` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5823` n `50` status `ready` deltaP `32.3232` edge `0.018` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.806` n `50` status `ready` deltaP `7.5928` edge `0.1962` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.7027` n `50` status `ready` deltaP `7.2195` edge `0.1525` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4546` n `50` status `ready` deltaP `21.7317` edge `0.0113` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.386` n `31` status `ready` deltaP `-1.2459` edge `0.1609` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3606` n `50` status `ready` deltaP `18.0299` edge `0.0201` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.4237` n `31` status `ready` deltaP `13.2364` edge `0.0052` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2238` n `31` status `ready` deltaP `11.6428` edge `-0.0033` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.2201` n `50` status `ready` deltaP `5.9461` edge `0.0056` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
