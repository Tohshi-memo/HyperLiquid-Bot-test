# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T06:07:32.288281+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6119`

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

- `news_risk_high->crypto_major_24h` score `96.3554` n `50` status `ready` deltaP `60.2292` edge `7.7867` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.562` n `50` status `ready` deltaP `48.0` edge `6.0058` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.1916` n `50` status `ready` deltaP `40.7014` edge `1.1785` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2614` n `50` status `ready` deltaP `36.0793` edge `1.1736` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8693` n `50` status `ready` deltaP `32.1341` edge `0.8545` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5988` n `50` status `ready` deltaP `41.6181` edge `0.4047` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5602` n `50` status `ready` deltaP `47.0347` edge `0.164` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.8542` n `50` status `ready` deltaP `46.9583` edge `0.0957` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1514` n `50` status `ready` deltaP `44.6707` edge `0.0724` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1904` n `50` status `ready` deltaP `12.9401` edge `0.308` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6992` n `50` status `ready` deltaP `33.6951` edge `0.0186` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.788` n `50` status `ready` deltaP `7.2934` edge `0.1967` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.6087` n `50` status `ready` deltaP `7.8293` edge `0.1406` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.306` n `50` status `ready` deltaP `20.9695` edge `0.004` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.26` n `50` status `ready` deltaP `17.1317` edge `0.0177` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2297` n `50` status `ready` deltaP `6.0958` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0466` n `50` status `ready` deltaP `2.9521` edge `0.0419` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.316` n `50` status `ready` deltaP `0.5569` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0502` n `50` status `ready` deltaP `-3.4085` edge `-0.0047` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
