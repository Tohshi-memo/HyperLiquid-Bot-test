# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T05:22:24.589079+00:00`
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

- `news_risk_high->crypto_major_24h` score `96.5546` n `50` status `ready` deltaP `60.2292` edge `7.8033` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.5824` n `50` status `ready` deltaP `48.0` edge `6.0075` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `16.8644` n `50` status `ready` deltaP `40.1806` edge `1.1547` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2676` n `50` status `ready` deltaP `36.2317` edge `1.1731` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8053` n `50` status `ready` deltaP `31.8293` edge `0.8512` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.6644` n `50` status `ready` deltaP `42.1389` edge `0.4067` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4945` n `50` status `ready` deltaP `46.5139` edge `0.162` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.7357` n `50` status `ready` deltaP `46.4375` edge `0.0893` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.115` n `50` status `ready` deltaP `44.3659` edge `0.0714` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.2095` n `50` status `ready` deltaP `13.0898` edge `0.3086` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6956` n `50` status `ready` deltaP `33.6951` edge `0.0183` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7772` n `50` status `ready` deltaP `7.1437` edge `0.1968` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5787` n `50` status `ready` deltaP `7.8293` edge `0.1381` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3072` n `50` status `ready` deltaP `20.9695` edge `0.0041` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2468` n `50` status `ready` deltaP `16.982` edge `0.0176` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2165` n `50` status `ready` deltaP `5.9461` edge `0.0053` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.049` n `50` status `ready` deltaP `2.9521` edge `0.0421` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3496` n `50` status `ready` deltaP `0.2575` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6026` n `50` status `ready` deltaP `-4.4491` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0604` n `50` status `ready` deltaP `-3.561` edge `-0.005` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
