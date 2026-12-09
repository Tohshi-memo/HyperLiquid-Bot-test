# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T11:07:39.372611+00:00`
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

- `news_risk_high->crypto_major_24h` score `93.4986` n `50` status `ready` deltaP `57.625` edge `7.566` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.65` n `50` status `ready` deltaP `48.0` edge `5.9298` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.3066` n `50` status `ready` deltaP `44.1736` edge `1.3316` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.537` n `50` status `ready` deltaP `33.6402` edge `1.1295` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8755` n `50` status `ready` deltaP `32.2866` edge `0.854` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4218` n `50` status `ready` deltaP `40.5764` edge `0.3969` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.97` n `50` status `ready` deltaP `50.5069` edge `0.175` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.5964` n `50` status `ready` deltaP `50.4306` edge `0.1344` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.4174` n `31` status `ready` deltaP `18.4083` edge `0.3574` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2994` n `50` status `ready` deltaP `45.8902` edge `0.0766` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9601` n `50` status `ready` deltaP `11.8922` edge `0.2958` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5957` n `50` status `ready` deltaP `32.4756` edge `0.0181` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7796` n `50` status `ready` deltaP `7.4431` edge `0.195` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.6703` n `50` status `ready` deltaP `7.2195` edge `0.1498` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.445` n `50` status `ready` deltaP `21.7317` edge `0.0105` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3596` n `31` status `ready` deltaP `-1.3956` edge `0.1597` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3462` n `50` status `ready` deltaP `17.8802` edge `0.0199` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.416` n `31` status `ready` deltaP `13.0867` edge `0.0052` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2145` n `31` status `ready` deltaP `11.4931` edge `-0.0035` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.2082` n `50` status `ready` deltaP `5.7964` edge `0.0056` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
