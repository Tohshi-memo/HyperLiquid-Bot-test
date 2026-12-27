# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T01:52:31.387475+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11803`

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

- `news_risk_high->unknown_24h` score `955.3153` n `48` status `ready` deltaP `6.5858` edge `79.5657` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.8025` n `74` status `ready` deltaP `-3.3581` edge `1.7002` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.7848` n `89` status `ready` deltaP `29.7666` edge `0.6129` maxDD `-17.009`
- `market_context_high->index_24h` score `2.7432` n `89` status `ready` deltaP `34.0272` edge `0.0506` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.767` n `89` status `ready` deltaP `21.3756` edge `0.1042` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `1.4268` n `48` status `ready` deltaP `20.2267` edge `0.0185` maxDD `-0.0887`
- `news_risk_high->metal_4h` score `1.2119` n `74` status `ready` deltaP `21.6916` edge `-0.0004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `1.1966` n `48` status `ready` deltaP `25.0975` edge `-0.0265` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6281` n `74` status `ready` deltaP `11.4096` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.5239` n `48` status `ready` deltaP `15.3596` edge `0.0637` maxDD `-1.9142`
- `news_risk_high->metal_1h` score `0.2053` n `74` status `ready` deltaP `7.8168` edge `-0.0022` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0919` n `113` status `ready` deltaP `6.3026` edge `0.0137` maxDD `-0.7333`
- `market_context_high->index_1h` score `-0.1056` n `125` status `ready` deltaP `8.4982` edge `0.0014` maxDD `-0.7271`
- `market_context_high->metal_4h` score `-0.1551` n `113` status `ready` deltaP `4.8416` edge `0.0145` maxDD `-2.3332`
- `news_risk_high->crypto_alt_1h` score `-0.1838` n `74` status `ready` deltaP `6.2996` edge `0.033` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.2214` n `125` status `ready` deltaP `4.606` edge `0.0071` maxDD `-0.9622`
- `market_context_high->equity_4h` score `-0.3058` n `113` status `ready` deltaP `6.1839` edge `0.1074` maxDD `-8.6936`
- `news_risk_high->index_1h` score `-0.3177` n `74` status `ready` deltaP `-1.8045` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.5884` n `113` status `ready` deltaP `8.8685` edge `0.0514` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
