# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T01:07:30.552855+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11923`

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

- `news_risk_high->unknown_24h` score `967.6369` n `45` status `ready` deltaP `6.5858` edge `80.5925` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7317` n `74` status `ready` deltaP `-3.3581` edge `1.6943` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.1343` n `92` status `ready` deltaP `27.5752` edge `0.5858` maxDD `-17.009`
- `market_context_high->index_24h` score `2.3669` n `92` status `ready` deltaP `31.4991` edge `0.0486` maxDD `-1.2412`
- `news_risk_high->fx_24h` score `1.9303` n `45` status `ready` deltaP `24.949` edge `0.0202` maxDD `-0.0538`
- `market_context_high->metal_24h` score `1.8592` n `92` status `ready` deltaP `22.1084` edge `0.107` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2509` n `74` status `ready` deltaP `22.149` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `1.0858` n `45` status `ready` deltaP `23.8475` edge `-0.0274` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `0.9178` n `45` status `ready` deltaP `19.5263` edge `0.0703` maxDD `-1.6252`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2294` n `74` status `ready` deltaP `8.2659` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1402` n `125` status `ready` deltaP `7.8479` edge `0.0013` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.1924` n `74` status `ready` deltaP `6.1499` edge `0.0329` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3092` n `74` status `ready` deltaP `-1.6548` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.3244` n `113` status `ready` deltaP `4.1051` edge `0.0131` maxDD `-0.7333`
- `market_context_high->metal_4h` score `-0.3739` n `113` status `ready` deltaP `2.6441` edge `0.0136` maxDD `-2.3332`
- `market_context_high->metal_1h` score `-0.4211` n `125` status `ready` deltaP `2.6551` edge `0.007` maxDD `-0.9622`
- `market_context_high->equity_4h` score `-0.5416` n `113` status `ready` deltaP `3.9864` edge `0.1004` maxDD `-9.3798`
- `news_risk_high->crypto_major_1h` score `-0.6162` n `74` status `ready` deltaP `2.7068` edge `-0.002` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
