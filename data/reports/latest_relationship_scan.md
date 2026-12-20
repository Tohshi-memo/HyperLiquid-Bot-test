# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T03:52:27.375986+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8381`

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

- `news_risk_high->unknown_4h` score `778.1986` n `46` status `ready` deltaP `10.0942` edge `64.7898` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `220.7062` n `39` status `ready` deltaP `-2.8312` edge `18.4208` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3327` n `46` status `ready` deltaP `8.0643` edge `4.0744` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.37` n `39` status `ready` deltaP `30.2217` edge `0.0004` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2637` n `46` status `ready` deltaP `20.2545` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7938` n `46` status `ready` deltaP `13.3429` edge `0.0029` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.776` n `65` status `ready` deltaP `10.0141` edge `0.0302` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.4404` n `46` status `ready` deltaP `9.8025` edge `0.0097` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.264` n `46` status `ready` deltaP `11.5191` edge `-0.0098` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.0968` n `77` status `ready` deltaP `3.4976` edge `0.0104` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.1841` n `65` status `ready` deltaP `4.803` edge `-0.0004` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.5225` n `77` status `ready` deltaP `-2.4983` edge `-0.0039` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6009` n `46` status `ready` deltaP `-5.7732` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-1.0816` n `65` status `ready` deltaP `-9.0572` edge `0.0012` maxDD `-0.3589`
- `market_context_high->metal_1h` score `-1.4296` n `77` status `ready` deltaP `-8.1422` edge `-0.0063` maxDD `-0.6841`
- `news_risk_high->index_1h` score `-1.5207` n `46` status `ready` deltaP `-10.7915` edge `-0.0066` maxDD `-0.1878`
- `market_context_high->crypto_alt_1h` score `-1.7951` n `77` status `ready` deltaP `2.9474` edge `-0.0669` maxDD `-4.8541`
- `market_context_high->equity_4h` score `-1.8162` n `65` status `ready` deltaP `-11.3438` edge `-0.038` maxDD `-3.5375`
- `market_context_high->index_1h` score `-1.8452` n `77` status `ready` deltaP `-14.4335` edge `-0.0071` maxDD `-0.3685`
- `news_risk_high->commodity_1h` score `-2.0029` n `46` status `ready` deltaP `-16.2653` edge `-0.0057` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
