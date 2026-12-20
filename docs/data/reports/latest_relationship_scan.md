# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T07:22:32.452603+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8235`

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

- `news_risk_high->unknown_4h` score `799.5281` n `46` status `ready` deltaP `10.7039` edge `66.5632` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `327.0778` n `39` status `ready` deltaP `-2.8312` edge `27.2851` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `55.2199` n `46` status `ready` deltaP `8.0643` edge `4.565` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4333` n `39` status `ready` deltaP `30.5689` edge `0.0062` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2709` n `46` status `ready` deltaP `20.2545` edge `0.0055` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7819` n `46` status `ready` deltaP `13.1932` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4952` n `46` status `ready` deltaP `10.4123` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.2031` n `86` status `ready` deltaP `1.7268` edge `0.0084` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.5915` n `46` status `ready` deltaP `-5.6235` edge `0.0003` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.5918` n `74` status `ready` deltaP `2.987` edge `0.023` maxDD `-0.3786`
- `market_context_high->fx_1h` score `-0.7711` n `86` status `ready` deltaP `-2.5902` edge `-0.0043` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.0966` n `86` status `ready` deltaP `1.4622` edge `-0.048` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.226` n `86` status `ready` deltaP `-3.3387` edge `-0.0046` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.3716` n `74` status `ready` deltaP `-10.8315` edge `-0.0017` maxDD `-0.4881`
- `news_risk_high->index_1h` score `-1.4943` n `46` status `ready` deltaP `-10.4921` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.5731` n `86` status `ready` deltaP `-11.0987` edge `-0.0066` maxDD `-0.3732`
- `market_context_high->fx_4h` score `-1.6153` n `74` status `ready` deltaP `-2.3071` edge `-0.005` maxDD `-0.4714`
- `news_risk_high->commodity_1h` score `-1.9658` n `46` status `ready` deltaP `-15.8162` edge `-0.0056` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.4505` n `46` status `ready` deltaP `5.3022` edge `-0.1724` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
