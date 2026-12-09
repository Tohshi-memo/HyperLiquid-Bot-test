# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T13:22:27.045571+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9314`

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

- `news_risk_high->crypto_major_24h` score `91.4452` n `50` status `ready` deltaP `56.0625` edge `7.4053` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.8676` n `50` status `ready` deltaP `48.0` edge `5.8646` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.7611` n `31` status `ready` deltaP `54.2683` edge `1.6183` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.8672` n `50` status `ready` deltaP `45.7361` edge `1.3679` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1825` n `50` status `ready` deltaP `32.2683` edge `1.1091` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8914` n `50` status `ready` deltaP `32.5915` edge `0.8533` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.3143` n `31` status `ready` deltaP `33.2367` edge `0.772` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3678` n `50` status `ready` deltaP `40.5764` edge `0.3924` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0761` n `50` status `ready` deltaP `51.5486` edge `0.1769` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8283` n `50` status `ready` deltaP `51.125` edge `0.1491` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2867` n `31` status `ready` deltaP `17.9592` edge `0.3495` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2982` n `50` status `ready` deltaP `45.8902` edge `0.0765` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8294` n `50` status `ready` deltaP `11.4431` edge `0.2879` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4631` n `50` status `ready` deltaP `31.1037` edge `0.0162` maxDD `-0.1304`
- `market_context_high->equity_4h` score `2.0195` n `31` status `ready` deltaP `16.3454` edge `0.1117` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.9563` n `31` status `ready` deltaP `24.5231` edge `0.0307` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8343` n `50` status `ready` deltaP `7.8293` edge `0.1594` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.8107` n `50` status `ready` deltaP `7.8922` edge `0.1946` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6925` n `31` status `ready` deltaP `20.6382` edge `0.0217` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5561` n `50` status `ready` deltaP `22.3415` edge `0.0157` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
