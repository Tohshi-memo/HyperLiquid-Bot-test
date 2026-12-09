# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T08:52:26.114273+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7579`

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

- `news_risk_high->crypto_major_24h` score `95.0018` n `50` status `ready` deltaP `59.0139` edge `7.682` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.1552` n `50` status `ready` deltaP `48.0` edge `5.9719` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.4268` n `50` status `ready` deltaP `42.6111` edge `1.2687` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8296` n `50` status `ready` deltaP `34.4024` edge `1.1488` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8407` n `50` status `ready` deltaP `32.2866` edge `0.8511` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4506` n `50` status `ready` deltaP `40.5764` edge `0.3993` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7946` n `50` status `ready` deltaP `48.9444` edge `0.1708` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.283` n `50` status `ready` deltaP `48.8681` edge `0.1187` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.246` n `50` status `ready` deltaP `45.4329` edge `0.0752` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0609` n `50` status `ready` deltaP `12.3413` edge `0.3012` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7076` n `50` status `ready` deltaP `33.6951` edge `0.0193` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7844` n `50` status `ready` deltaP `7.4431` edge `0.1954` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5455` n `50` status `ready` deltaP `7.2195` edge `0.1394` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3982` n `50` status `ready` deltaP `21.7317` edge `0.0066` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2755` n `50` status `ready` deltaP `17.2814` edge `0.018` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2189` n `50` status `ready` deltaP `5.9461` edge `0.0055` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0047` n `50` status `ready` deltaP `2.6527` edge `0.0404` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2909` n `50` status `ready` deltaP `0.8563` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6026` n `50` status `ready` deltaP `-4.4491` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0407` n `50` status `ready` deltaP `-3.2561` edge `-0.0045` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
