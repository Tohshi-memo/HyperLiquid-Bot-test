# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T08:37:27.225019+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7727`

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

- `news_risk_high->crypto_major_24h` score `95.1524` n `50` status `ready` deltaP `59.1875` edge `7.6934` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.2044` n `50` status `ready` deltaP `48.0` edge `5.976` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.3229` n `50` status `ready` deltaP `42.4375` edge `1.2612` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8778` n `50` status `ready` deltaP `34.5549` edge `1.1518` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8467` n `50` status `ready` deltaP `32.2866` edge `0.8516` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4554` n `50` status `ready` deltaP `40.5764` edge `0.3997` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7747` n `50` status `ready` deltaP `48.7708` edge `0.1703` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.2535` n `50` status `ready` deltaP `48.6944` edge `0.1174` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2314` n `50` status `ready` deltaP `45.2805` edge `0.075` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0896` n `50` status `ready` deltaP `12.491` edge `0.3026` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7076` n `50` status `ready` deltaP `33.6951` edge `0.0193` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7904` n `50` status `ready` deltaP `7.4431` edge `0.1959` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5419` n `50` status `ready` deltaP `7.2195` edge `0.1391` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3836` n `50` status `ready` deltaP `21.5793` edge `0.0064` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2612` n `50` status `ready` deltaP `17.1317` edge `0.0178` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2177` n `50` status `ready` deltaP `5.9461` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0071` n `50` status `ready` deltaP `2.6527` edge `0.0406` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2909` n `50` status `ready` deltaP `0.8563` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6026` n `50` status `ready` deltaP `-4.4491` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0407` n `50` status `ready` deltaP `-3.2561` edge `-0.0045` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
