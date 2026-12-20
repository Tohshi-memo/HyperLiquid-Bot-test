# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T03:07:53.278751+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8399`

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

- `news_risk_high->unknown_4h` score `775.4098` n `46` status `ready` deltaP `10.0942` edge `64.5574` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.179` n `39` status `ready` deltaP `-2.8312` edge `18.4602` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5055` n `46` status `ready` deltaP `8.3637` edge `4.0868` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.3336` n `39` status `ready` deltaP `29.7009` edge `-0.0008` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2637` n `46` status `ready` deltaP `20.2545` edge `0.0049` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1295` n `62` status `ready` deltaP `12.6868` edge `0.0335` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7926` n `46` status `ready` deltaP `13.3429` edge `0.0028` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4137` n `46` status `ready` deltaP `9.4976` edge `0.0095` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2466` n `46` status `ready` deltaP `11.2142` edge `-0.01` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.2301` n `74` status `ready` deltaP `5.5592` edge `0.0114` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.0295` n `62` status `ready` deltaP `7.6318` edge `-0.0002` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4864` n `74` status `ready` deltaP `-1.8045` edge `-0.0039` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.5931` n `46` status `ready` deltaP `-5.6235` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.9804` n `62` status `ready` deltaP `-7.4302` edge `0.0025` maxDD `-0.2926`
- `market_context_high->metal_1h` score `-1.129` n `74` status `ready` deltaP `-6.4574` edge `-0.0058` maxDD `-0.6186`
- `market_context_high->crypto_alt_1h` score `-1.4947` n `74` status `ready` deltaP `3.9044` edge `-0.0629` maxDD `-4.3484`
- `market_context_high->equity_4h` score `-1.5274` n `62` status `ready` deltaP `-9.7167` edge `-0.0219` maxDD `-2.7314`
- `news_risk_high->index_1h` score `-1.5446` n `46` status `ready` deltaP `-11.0909` edge `-0.0066` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.7427` n `74` status `ready` deltaP `-13.206` edge `-0.007` maxDD `-0.3482`
- `news_risk_high->commodity_1h` score `-2.0161` n `46` status `ready` deltaP `-16.415` edge `-0.0058` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
