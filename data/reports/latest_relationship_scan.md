# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T01:52:33.092727+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11974`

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

- `news_risk_high->unknown_1h` score `16.3357` n `51` status `ready` deltaP `0.4667` edge `1.3858` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7817` n `39` status `ready` deltaP `27.1733` edge `0.2753` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1851` n `39` status `ready` deltaP `18.7735` edge `0.2127` maxDD `-3.461`
- `news_risk_high->metal_4h` score `2.0019` n `39` status `ready` deltaP `28.2403` edge `0.0082` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.747` n `39` status `ready` deltaP `21.877` edge `0.036` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `0.9971` n `51` status `ready` deltaP `13.9574` edge `0.0852` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.8428` n `51` status `ready` deltaP `14.0924` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4861` n `39` status `ready` deltaP `18.0387` edge `0.0` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.378` n `139` status `ready` deltaP `12.1043` edge `0.0586` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.2039` n `51` status `ready` deltaP `7.94` edge `-0.0032` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `-0.0522` n `51` status `ready` deltaP `4.6172` edge `0.0277` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4522` n `139` status `ready` deltaP `2.0355` edge `0.0008` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4608` n `139` status `ready` deltaP `9.7104` edge `0.0283` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9394` n `139` status `ready` deltaP `-3.1706` edge `0.0084` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0082` n `139` status `ready` deltaP `-0.5736` edge `0.0079` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0527` n `139` status `ready` deltaP `-2.7636` edge `-0.01` maxDD `-2.19`
- `market_context_high->equity_24h` score `-1.4196` n `139` status `ready` deltaP `5.9237` edge `0.3082` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
