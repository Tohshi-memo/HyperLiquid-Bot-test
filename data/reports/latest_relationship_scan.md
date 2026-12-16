# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T08:52:27.625896+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `777.6941` n `39` status `ready` deltaP `2.0638` edge `64.8013` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `68.0955` n `39` status `ready` deltaP `-2.8312` edge `5.7032` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9086` n `39` status `ready` deltaP `43.4162` edge `0.3661` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.6969` n `39` status `ready` deltaP `21.3376` edge `0.0333` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1063` n `39` status `ready` deltaP `18.3162` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8442` n `39` status `ready` deltaP `15.2518` edge `0.0397` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4477` n `39` status `ready` deltaP `11.2199` edge `0.0083` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3817` n `39` status `ready` deltaP `-5.2319` edge `0.0087` maxDD `-0.1536`
- `news_risk_high->index_1h` score `-0.7034` n `39` status `ready` deltaP `-1.451` edge `-0.001` maxDD `-0.1687`
- `news_risk_high->fx_1h` score `-0.7043` n `39` status `ready` deltaP `-7.7768` edge `0.0002` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-1.3281` n `39` status `ready` deltaP `9.4864` edge `-0.0564` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7672` n `39` status `ready` deltaP `-5.8115` edge `-0.0363` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.9325` n `39` status `ready` deltaP `-15.6973` edge `0.0024` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.2478` n `39` status `ready` deltaP `-9.8726` edge `-0.1007` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.3653` n `39` status `ready` deltaP `-19.0705` edge `0.0658` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.7401` n `39` status `ready` deltaP `-14.6768` edge `-0.0219` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-3.0055` n `39` status `ready` deltaP `-11.5111` edge `-0.0728` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.2324` n `39` status `ready` deltaP `-17.0045` edge `-0.0635` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.946` n `39` status `ready` deltaP `-22.3226` edge `-0.1159` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.1928` n `39` status `ready` deltaP `-39.2361` edge `0.2409` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
