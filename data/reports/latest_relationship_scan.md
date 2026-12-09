# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T10:07:24.159078+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7596`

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

- `news_risk_high->crypto_major_24h` score `94.2454` n `50` status `ready` deltaP `58.3194` edge `7.6236` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.9284` n `50` status `ready` deltaP `48.0` edge `5.953` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.9319` n `50` status `ready` deltaP `43.4792` edge `1.305` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.679` n `50` status `ready` deltaP `33.9451` edge `1.1393` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8563` n `50` status `ready` deltaP `32.2866` edge `0.8524` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4362` n `50` status `ready` deltaP `40.5764` edge `0.3981` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8928` n `50` status `ready` deltaP `49.8125` edge `0.1732` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.446` n `50` status `ready` deltaP `49.7361` edge `0.1265` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1344` n `30` status `ready` deltaP `17.3752` edge `0.3407` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2848` n `50` status `ready` deltaP `45.7378` edge `0.0764` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0033` n `50` status `ready` deltaP `12.0419` edge `0.2984` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6529` n `50` status `ready` deltaP `33.0854` edge `0.0188` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7796` n `50` status `ready` deltaP `7.4431` edge `0.195` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5875` n `50` status `ready` deltaP `7.2195` edge `0.1429` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4186` n `50` status `ready` deltaP `21.7317` edge `0.0083` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3594` n `50` status `ready` deltaP `18.0299` edge `0.02` maxDD `-0.1532`
- `market_context_high->crypto_alt_1h` score `1.091` n `30` status `ready` deltaP `-3.2236` edge `0.1495` maxDD `-1.6343`
- `market_context_high->commodity_1h` score `0.3627` n `30` status `ready` deltaP `13.3632` edge `-0.0019` maxDD `-0.9215`
- `market_context_high->fx_1h` score `0.3535` n `30` status `ready` deltaP `11.9461` edge `0.0048` maxDD `-0.1294`
- `news_risk_high->fx_1h` score `0.2201` n `50` status `ready` deltaP `5.9461` edge `0.0056` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
