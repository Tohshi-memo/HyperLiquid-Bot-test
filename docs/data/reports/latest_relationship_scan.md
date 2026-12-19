# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T23:07:29.280385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8495`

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

- `news_risk_high->unknown_4h` score `772.2458` n `46` status `ready` deltaP `8.5698` edge `64.3039` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `223.3178` n `39` status `ready` deltaP `-2.1367` edge `18.6338` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.629` n `46` status `ready` deltaP `8.6631` edge `4.0951` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1729` n `39` status `ready` deltaP `27.2703` edge `-0.0052` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.9368` n `46` status `ready` deltaP `8.583` edge `0.0448` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.8791` n `58` status `ready` deltaP `12.2961` edge `0.0164` maxDD `-0.3427`
- `market_context_high->unknown_1h` score `0.7628` n `58` status `ready` deltaP `9.6376` edge `0.0185` maxDD `-0.5344`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.3611` n `46` status `ready` deltaP `14.0376` edge `-0.0004` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.2577` n `46` status `ready` deltaP `7.6684` edge `0.0087` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2221` n `46` status `ready` deltaP `10.7569` edge `-0.0101` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.0101` n `58` status `ready` deltaP `12.5955` edge `-0.0113` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.2047` n `58` status `ready` deltaP `3.7477` edge `-0.0048` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.7619` n `46` status `ready` deltaP `-4.2683` edge `0.0091` maxDD `-0.2659`
- `market_context_high->equity_4h` score `-0.8582` n `46` status `ready` deltaP `-6.5549` edge `0.0385` maxDD `-2.386`
- `market_context_high->metal_1h` score `-0.892` n `58` status `ready` deltaP `-4.0471` edge `-0.0067` maxDD `-0.5858`
- `market_context_high->index_1h` score `-1.5218` n `58` status `ready` deltaP `-10.4894` edge `-0.0071` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.6429` n `46` status `ready` deltaP `-12.2885` edge `-0.0068` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
