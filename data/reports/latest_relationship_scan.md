# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T12:22:44.485683+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.5136` n `50` status `ready` deltaP `56.7569` edge `7.4897` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.2984` n `50` status `ready` deltaP `48.0` edge `5.9005` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.7109` n `50` status `ready` deltaP `45.0417` edge `1.3595` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3957` n `50` status `ready` deltaP `32.878` edge `1.1228` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.954` n `50` status `ready` deltaP `32.7439` edge `0.8575` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3918` n `50` status `ready` deltaP `40.5764` edge `0.3944` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0586` n `50` status `ready` deltaP `51.375` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7563` n `50` status `ready` deltaP `51.125` edge `0.1431` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.457` n `31` status `ready` deltaP `18.558` edge `0.3597` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3102` n `50` status `ready` deltaP `45.8902` edge `0.0775` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9997` n `50` status `ready` deltaP `12.0419` edge `0.2981` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5227` n `50` status `ready` deltaP `31.7134` edge `0.0171` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8815` n `50` status `ready` deltaP `8.0419` edge `0.1995` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.8367` n `50` status `ready` deltaP `7.8293` edge `0.1596` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.5211` n `50` status `ready` deltaP `22.189` edge `0.0138` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4615` n `31` status `ready` deltaP `-0.7968` edge `0.1642` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3462` n `50` status `ready` deltaP `17.8802` edge `0.0199` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.3988` n `31` status `ready` deltaP `12.7873` edge `0.005` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2145` n `31` status `ready` deltaP `11.4931` edge `-0.0035` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.1818` n `50` status `ready` deltaP `5.497` edge `0.0054` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
