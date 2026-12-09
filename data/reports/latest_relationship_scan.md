# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T07:37:29.546411+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `95.7576` n `50` status `ready` deltaP `59.8819` edge `7.7392` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.4168` n `50` status `ready` deltaP `48.0` edge `5.9937` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.8882` n `50` status `ready` deltaP `41.7431` edge `1.2296` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0514` n `50` status `ready` deltaP `35.1646` edge `1.1622` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8852` n `50` status `ready` deltaP `32.439` edge `0.8538` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.471` n `50` status `ready` deltaP `40.5764` edge `0.401` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6915` n `50` status `ready` deltaP `48.0764` edge `0.168` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1091` n `50` status `ready` deltaP `48.0` edge `0.11` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2242` n `50` status `ready` deltaP `45.2805` edge `0.0744` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1604` n `50` status `ready` deltaP `12.7904` edge `0.3065` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7052` n `50` status `ready` deltaP `33.6951` edge `0.0191` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8192` n `50` status `ready` deltaP `7.5928` edge `0.1973` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5577` n `50` status `ready` deltaP `7.372` edge `0.1394` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3326` n `50` status `ready` deltaP `21.122` edge `0.0052` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2755` n `50` status `ready` deltaP `17.2814` edge `0.018` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2177` n `50` status `ready` deltaP `5.9461` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0119` n `50` status `ready` deltaP `2.6527` edge `0.041` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3016` n `50` status `ready` deltaP `0.7066` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0581` n `50` status `ready` deltaP `-3.561` edge `-0.0047` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
