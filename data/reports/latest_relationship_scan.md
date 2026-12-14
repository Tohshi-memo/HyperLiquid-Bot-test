# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T01:52:31.506556+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `720.7176` n `39` status `ready` deltaP `-0.2228` edge `60.0685` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `551.6164` n `52` status `ready` deltaP `3.125` edge `45.9472` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.0771` n `57` status `ready` deltaP `5.7151` edge `18.1455` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `72.1677` n `57` status `ready` deltaP `4.1444` edge `5.9934` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6101` n `52` status `ready` deltaP `29.1667` edge `1.1064` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4355` n `52` status `ready` deltaP `32.7457` edge `1.0107` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.5166` n `52` status `ready` deltaP `13.6885` edge `0.6151` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1609` n `57` status `ready` deltaP `13.6125` edge `0.2591` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.7804` n `52` status `ready` deltaP `19.2174` edge `0.1506` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.1795` n `52` status `ready` deltaP `20.0187` edge `0.0869` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.1718` n `57` status `ready` deltaP `8.1221` edge `0.4898` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.648` n `57` status `ready` deltaP `15.7521` edge `0.0571` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5583` n `39` status `ready` deltaP `20.8803` edge `0.0248` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5167` n `57` status `ready` deltaP `12.7928` edge `0.0837` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4161` n `57` status `ready` deltaP `19.7208` edge `0.0177` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1929` n `39` status `ready` deltaP `19.0627` edge `0.059` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.064` n `52` status `ready` deltaP `22.7698` edge `0.0218` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8432` n `39` status `ready` deltaP `15.2674` edge `0.0031` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6653` n `57` status `ready` deltaP `3.8949` edge `0.1272` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4189` n `57` status `ready` deltaP `13.9248` edge `0.0018` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
