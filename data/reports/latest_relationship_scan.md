# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T10:07:29.383170+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `4883`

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

- `market_context_high->unknown_4h` score `731.5037` n `39` status `ready` deltaP `4.1159` edge `60.9312` maxDD `0.0`
- `market_context_high->unknown_1h` score `249.0116` n `39` status `ready` deltaP `2.9556` edge `20.7399` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.6996` n `39` status `ready` deltaP `72.5694` edge `5.3245` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `61.3655` n `39` status `ready` deltaP `67.7083` edge `4.6624` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5444` n `39` status `ready` deltaP `41.3194` edge `2.2699` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.6949` n `39` status `ready` deltaP `55.3627` edge `1.9439` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1566` n `39` status `ready` deltaP `50.4573` edge `1.51` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6795` n `53` status `ready` deltaP `35.2853` edge `1.1346` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8437` n `53` status `ready` deltaP `31.5894` edge `0.856` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.2151` n `39` status `ready` deltaP `32.2516` edge `0.7286` maxDD `-3.3879`
- `market_context_high->equity_4h` score `9.1091` n `39` status `ready` deltaP `39.8413` edge `0.5023` maxDD `-0.0388`
- `market_context_high->crypto_major_1h` score `6.9912` n `39` status `ready` deltaP `21.3074` edge `0.5086` maxDD `-2.7775`
- `market_context_high->index_24h` score `6.6879` n `39` status `ready` deltaP `46.3542` edge `0.2483` maxDD `0.0`
- `market_context_high->crypto_alt_1h` score `5.7478` n `39` status `ready` deltaP `18.9122` edge `0.4007` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2467` n `53` status `ready` deltaP `38.7167` edge `0.0367` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2044` n `53` status `ready` deltaP `38.8691` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7355` n `53` status `ready` deltaP `11.2445` edge `0.2814` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.2417` n `39` status `ready` deltaP `22.1975` edge `0.0665` maxDD `-0.214`
- `market_context_high->commodity_4h` score `1.907` n `39` status `ready` deltaP `15.3495` edge `0.0995` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `1.4102` n `53` status `ready` deltaP `5.0757` edge `0.18` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
