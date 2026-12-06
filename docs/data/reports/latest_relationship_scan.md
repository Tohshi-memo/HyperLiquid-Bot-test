# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T08:07:31.571830+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4513`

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

- `market_context_high->unknown_4h` score `868.3403` n `47` status `ready` deltaP `3.6585` edge `72.3373` maxDD `0.0`
- `market_context_high->unknown_1h` score `279.8615` n `47` status `ready` deltaP `3.8285` edge `23.3049` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.8216` n `47` status `ready` deltaP `71.875` edge `5.3393` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.1545` n `47` status `ready` deltaP `67.3611` edge `4.5638` maxDD `0.0`
- `market_context_high->equity_24h` score `29.6596` n `47` status `ready` deltaP `40.625` edge `2.2008` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.875` n `47` status `ready` deltaP `55.4943` edge `1.8747` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.6622` n `47` status `ready` deltaP `50.4573` edge `1.4688` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.9193` n `52` status `ready` deltaP `36.4682` edge `1.1467` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8998` n `52` status `ready` deltaP `31.2265` edge `0.8631` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.3647` n `47` status `ready` deltaP `40.5618` edge `0.5188` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6776` n `47` status `ready` deltaP `44.9653` edge `0.2567` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.2336` n `47` status `ready` deltaP `37.4889` edge `0.6416` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `5.0437` n `47` status `ready` deltaP `14.6643` edge `0.3906` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `3.5915` n `47` status `ready` deltaP `10.7402` edge `0.2949` maxDD `-3.0436`
- `news_risk_high->commodity_4h` score `3.2952` n `52` status `ready` deltaP `39.1886` edge `0.0376` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2323` n `52` status `ready` deltaP `39.1886` edge `0.0264` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8554` n `53` status `ready` deltaP `11.6936` edge `0.2884` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4958` n `47` status `ready` deltaP `25.0584` edge `0.0686` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5984` n `53` status `ready` deltaP `6.1236` edge `0.1887` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4034` n `52` status `ready` deltaP `21.5877` edge `0.008` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
