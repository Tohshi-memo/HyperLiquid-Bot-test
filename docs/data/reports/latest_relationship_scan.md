# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T12:52:33.505220+00:00`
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

- `news_risk_high->unknown_4h` score `782.7759` n `39` status `ready` deltaP `2.826` edge `65.2197` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `220.3389` n `31` status `ready` deltaP `0.6375` edge `18.3765` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `75.3951` n `39` status `ready` deltaP `-2.8312` edge `6.3115` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7347` n `39` status `ready` deltaP `41.3328` edge `0.3577` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.9792` n `39` status `ready` deltaP `23.4717` edge `0.0426` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.8134` n `31` status `ready` deltaP `26.2072` edge `0.0808` maxDD `-0.8425`
- `news_risk_high->fx_4h` score `1.1926` n `39` status `ready` deltaP `19.2308` edge `0.0058` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8891` n `39` status `ready` deltaP `15.7091` edge `0.0424` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.8767` n `31` status `ready` deltaP `17.5101` edge `0.0181` maxDD `-0.4615`
- `news_risk_high->metal_1h` score `0.4602` n `39` status `ready` deltaP `11.3696` edge `0.0089` maxDD `-0.056`
- `market_context_high->metal_1h` score `-0.0859` n `31` status `ready` deltaP `4.0081` edge `0.0153` maxDD `-0.243`
- `market_context_high->equity_1h` score `-0.3421` n `31` status `ready` deltaP `-0.8644` edge `0.0164` maxDD `-0.798`
- `news_risk_high->commodity_1h` score `-0.43` n `39` status `ready` deltaP `-5.9804` edge `0.0075` maxDD `-0.1536`
- `market_context_high->crypto_major_1h` score `-0.4982` n `31` status `ready` deltaP `1.4632` edge `0.0166` maxDD `-2.4297`
- `news_risk_high->crypto_major_4h` score `-0.518` n `39` status `ready` deltaP `11.9255` edge `0.0312` maxDD `-10.1694`
- `news_risk_high->fx_1h` score `-0.6288` n `39` status `ready` deltaP `-6.4295` edge `0.0009` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7249` n `39` status `ready` deltaP `-1.7504` edge `-0.0008` maxDD `-0.1687`
- `market_context_high->index_1h` score `-0.8615` n `31` status `ready` deltaP `-2.7429` edge `0.0019` maxDD `-0.0993`
- `market_context_high->fx_1h` score `-1.3768` n `31` status `ready` deltaP `-8.7454` edge `-0.0104` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.712` n `39` status `ready` deltaP `-5.6618` edge `-0.0327` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
