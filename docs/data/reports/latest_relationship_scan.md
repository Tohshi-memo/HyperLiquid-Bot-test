# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T05:52:32.976694+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11941`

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

- `news_risk_high->unknown_1h` score `5.0246` n `58` status `ready` deltaP `0.4233` edge `0.4435` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `1.1486` n `58` status `ready` deltaP `17.8402` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.9304` n `55` status `ready` deltaP `25.9063` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.8097` n `58` status `ready` deltaP `8.9201` edge `0.06` maxDD `-1.4929`
- `news_risk_high->crypto_alt_4h` score `0.1894` n `55` status `ready` deltaP `12.7328` edge `0.0804` maxDD `-8.28`
- `market_context_high->metal_24h` score `0.1667` n `139` status `ready` deltaP `9.7622` edge `0.0566` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `0.1407` n `55` status `ready` deltaP `9.3792` edge `-0.0023` maxDD `-0.3754`
- `news_risk_high->metal_1h` score `0.1085` n `58` status `ready` deltaP `6.0758` edge `-0.003` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.3089` n `139` status `ready` deltaP `5.0091` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->commodity_4h` score `-0.4087` n `55` status `ready` deltaP `3.3813` edge `0.0095` maxDD `-1.0881`
- `market_context_high->index_1h` score `-0.4125` n `139` status `ready` deltaP `2.784` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4321` n `139` status `ready` deltaP `10.1569` edge `0.029` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5622` n `139` status `ready` deltaP `0.9585` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5684` n `139` status `ready` deltaP `9.0059` edge `-0.002` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8404` n `139` status `ready` deltaP `-1.3413` edge `0.0089` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9314` n `139` status `ready` deltaP `0.7984` edge `0.0086` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9565` n `58` status `ready` deltaP `0.0774` edge `-0.0265` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.0551` n `139` status `ready` deltaP `-2.7636` edge `-0.0103` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2159` n `58` status `ready` deltaP `-10.6494` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3954` n `139` status `ready` deltaP `6.0152` edge `0.3107` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
