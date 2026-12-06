# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T10:37:27.518947+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `4877`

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

- `market_context_high->unknown_4h` score `749.1989` n `37` status `ready` deltaP `4.1159` edge `62.4058` maxDD `0.0`
- `market_context_high->unknown_1h` score `241.2746` n `37` status `ready` deltaP `2.6784` edge `20.097` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.0384` n `37` status `ready` deltaP `72.5694` edge `5.2694` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `61.0607` n `37` status `ready` deltaP `67.7083` edge `4.637` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5924` n `37` status `ready` deltaP `41.3194` edge `2.2739` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.9602` n `37` status `ready` deltaP `55.2241` edge `1.8836` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.5218` n `37` status `ready` deltaP `50.4573` edge `1.4571` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7095` n `53` status `ready` deltaP `35.2853` edge `1.1371` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8461` n `53` status `ready` deltaP `31.5894` edge `0.8562` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.3953` n `37` status `ready` deltaP `30.5884` edge `0.7547` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.6345` n `37` status `ready` deltaP `39.5641` edge `0.4646` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6569` n `37` status `ready` deltaP `46.7014` edge `0.2434` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.6202` n `37` status `ready` deltaP `19.5056` edge `0.4897` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.6289` n `37` status `ready` deltaP `17.1104` edge `0.4028` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2211` n `53` status `ready` deltaP `38.4118` edge `0.0366` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2178` n `53` status `ready` deltaP `39.0216` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7223` n `53` status `ready` deltaP `11.2445` edge `0.2803` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.2255` n `37` status `ready` deltaP `18.371` edge `0.1059` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0939` n `37` status `ready` deltaP `20.9501` edge `0.0625` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3922` n `53` status `ready` deltaP `5.0757` edge `0.1785` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
