# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T07:52:29.216934+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4381`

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

- `market_context_high->unknown_4h` score `892.2155` n `48` status `ready` deltaP `3.6585` edge `74.3269` maxDD `0.0`
- `market_context_high->unknown_1h` score `276.4953` n `48` status `ready` deltaP `3.9171` edge `23.0238` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.68` n `48` status `ready` deltaP `71.875` edge `5.3275` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.9301` n `48` status `ready` deltaP `67.3611` edge `4.5451` maxDD `0.0`
- `market_context_high->equity_24h` score `29.5269` n `48` status `ready` deltaP `40.4514` edge `2.1909` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.2066` n `48` status `ready` deltaP `53.6077` edge `1.8356` maxDD `-0.3949`
- `market_context_high->crypto_alt_4h` score `21.0529` n `48` status `ready` deltaP `48.5265` edge `1.4387` maxDD `-0.2905`
- `news_risk_high->crypto_major_4h` score `16.0867` n `51` status `ready` deltaP `36.2058` edge `1.1624` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.9875` n `51` status `ready` deltaP `31.002` edge `0.8719` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.2276` n `48` status `ready` deltaP `40.4979` edge `0.5078` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6721` n `48` status `ready` deltaP `44.7917` edge `0.2574` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.1825` n `48` status `ready` deltaP `38.0208` edge `0.6315` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `4.534` n `48` status `ready` deltaP `13.5728` edge `0.3659` maxDD `-3.6172`
- `news_risk_high->commodity_4h` score `3.2881` n `51` status `ready` deltaP `39.0393` edge `0.038` maxDD `-0.2737`
- `market_context_high->crypto_alt_1h` score `3.2817` n `48` status `ready` deltaP `9.6931` edge `0.2788` maxDD `-3.262`
- `news_risk_high->fx_4h` score `3.2252` n `51` status `ready` deltaP `39.0393` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9034` n `53` status `ready` deltaP `11.8433` edge `0.2914` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.5011` n `48` status `ready` deltaP `25.3049` edge `0.0674` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.6296` n `53` status `ready` deltaP `6.2733` edge `0.1903` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3866` n `51` status `ready` deltaP `21.2877` edge `0.0086` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
