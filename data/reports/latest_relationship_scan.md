# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T07:52:37.955035+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8224`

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

- `news_risk_high->crypto_major_24h` score `95.6141` n `50` status `ready` deltaP `59.7083` edge `7.7284` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.3664` n `50` status `ready` deltaP `48.0` edge `5.9895` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.0005` n `50` status `ready` deltaP `41.9167` edge `1.2378` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.002` n `50` status `ready` deltaP `35.0122` edge `1.1591` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8744` n `50` status `ready` deltaP `32.439` edge `0.8529` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4674` n `50` status `ready` deltaP `40.5764` edge `0.4007` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7126` n `50` status `ready` deltaP `48.25` edge `0.1686` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1458` n `50` status `ready` deltaP `48.1736` edge `0.1119` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2266` n `50` status `ready` deltaP `45.2805` edge `0.0746` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1484` n `50` status `ready` deltaP `12.7904` edge `0.3055` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7064` n `50` status `ready` deltaP `33.6951` edge `0.0192` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8144` n `50` status `ready` deltaP `7.5928` edge `0.1969` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5529` n `50` status `ready` deltaP `7.372` edge `0.139` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3338` n `50` status `ready` deltaP `21.122` edge `0.0053` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2755` n `50` status `ready` deltaP `17.2814` edge `0.018` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2177` n `50` status `ready` deltaP `5.9461` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0071` n `50` status `ready` deltaP `2.6527` edge `0.0406` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.304` n `50` status `ready` deltaP `0.7066` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0581` n `50` status `ready` deltaP `-3.561` edge `-0.0047` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
