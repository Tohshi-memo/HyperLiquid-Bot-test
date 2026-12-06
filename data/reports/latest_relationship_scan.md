# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T16:52:29.080038+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5761`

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

- `market_context_high->unknown_4h` score `760.5689` n `36` status `ready` deltaP `4.1159` edge `63.3533` maxDD `0.0`
- `market_context_high->unknown_1h` score `232.4643` n `36` status `ready` deltaP `2.3785` edge `19.3648` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.6758` n `36` status `ready` deltaP `70.3125` edge `4.9209` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.2326` n `36` status `ready` deltaP `65.2778` edge `4.3342` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5432` n `36` status `ready` deltaP `41.3194` edge `2.2698` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.0226` n `36` status `ready` deltaP `54.8442` edge `1.808` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.6396` n `36` status `ready` deltaP `50.3049` edge `1.3846` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.2423` n `53` status `ready` deltaP `34.9805` edge `1.1002` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3995` n `53` status `ready` deltaP `31.437` edge `0.82` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4316` n `36` status `ready` deltaP `29.1667` edge `0.7672` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3237` n `36` status `ready` deltaP `39.4139` edge `0.4397` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8021` n `36` status `ready` deltaP `47.9167` edge `0.2474` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2637` n `36` status `ready` deltaP `18.829` edge `0.4645` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4283` n `36` status `ready` deltaP `16.5835` edge `0.3896` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2969` n `53` status `ready` deltaP `39.9362` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1517` n `53` status `ready` deltaP `37.6496` edge `0.0359` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6971` n `53` status `ready` deltaP `11.5439` edge `0.2762` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3459` n `36` status `ready` deltaP `19.4106` edge `0.109` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9711` n `36` status `ready` deltaP `19.9695` edge `0.0588` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3979` n `53` status `ready` deltaP `21.4134` edge `0.0087` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
