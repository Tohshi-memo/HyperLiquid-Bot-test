# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T11:22:27.071599+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `news_risk_high->unknown_4h` score `782.6143` n `39` status `ready` deltaP `2.2162` edge `65.2103` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `70.7019` n `39` status `ready` deltaP `-2.8312` edge `5.9204` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7896` n `39` status `ready` deltaP `42.0273` edge `0.3601` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.8786` n `39` status `ready` deltaP `22.7095` edge `0.0393` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1488` n `39` status `ready` deltaP `18.7735` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8875` n `39` status `ready` deltaP `15.7091` edge `0.0422` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4796` n `39` status `ready` deltaP `11.669` edge `0.0094` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.4113` n `39` status `ready` deltaP `-5.681` edge `0.0079` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6801` n `39` status `ready` deltaP `-7.3277` edge `0.0003` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7142` n `39` status `ready` deltaP `-1.6007` edge `-0.0009` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-0.8417` n `39` status `ready` deltaP `11.0108` edge `-0.0042` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7276` n `39` status `ready` deltaP `-5.5121` edge `-0.035` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.8621` n `39` status `ready` deltaP `-15.0876` edge `0.0042` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.1761` n `39` status `ready` deltaP `-9.5732` edge `-0.0935` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.1964` n `39` status `ready` deltaP `-17.3344` edge `0.0683` maxDD `-1.5283`
- `news_risk_high->equity_4h` score `-2.5945` n `39` status `ready` deltaP `-10.1392` edge `-0.0477` maxDD `-4.0731`
- `news_risk_high->fx_24h` score `-2.8348` n `39` status `ready` deltaP `-15.5449` edge `-0.024` maxDD `-1.3545`
- `news_risk_high->crypto_alt_1h` score `-3.224` n `39` status `ready` deltaP `-17.0045` edge `-0.0628` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.4892` n `39` status `ready` deltaP `-20.7982` edge `-0.088` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0474` n `39` status `ready` deltaP `-38.8889` edge `0.2507` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
