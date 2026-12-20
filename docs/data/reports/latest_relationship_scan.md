# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T01:37:28.554766+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8413`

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

- `news_risk_high->unknown_4h` score `772.272` n `46` status `ready` deltaP `9.332` edge `64.301` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.7958` n `39` status `ready` deltaP `-2.8312` edge `18.5116` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5498` n `46` status `ready` deltaP `8.6631` edge `4.0885` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.4286` n `56` status `ready` deltaP `15.5705` edge `0.0392` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2638` n `39` status `ready` deltaP `28.6592` edge `-0.0028` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2527` n `46` status `ready` deltaP `20.102` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6676` n `68` status `ready` deltaP `10.118` edge `0.0133` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.3662` n `56` status `ready` deltaP `14.0461` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.3357` n `46` status `ready` deltaP `8.583` edge `0.0091` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.3181` n `68` status `ready` deltaP `8.2247` edge `-0.0221` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.363` n `68` status `ready` deltaP `0.5988` edge `-0.0041` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6079` n `46` status `ready` deltaP `-5.9229` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.7519` n `56` status `ready` deltaP `-3.5061` edge `0.0053` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.8395` n `68` status `ready` deltaP `-3.54` edge `-0.0057` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.097` n `56` status `ready` deltaP `-5.7927` edge `0.0028` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.4949` n `68` status `ready` deltaP `-10.1972` edge `-0.0068` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.5818` n `46` status `ready` deltaP `-11.54` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.7574` n `68` status `ready` deltaP `-5.0898` edge `-0.0546` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
