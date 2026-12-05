# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T17:52:25.446237+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3915`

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

- `market_context_high->unknown_4h` score `846.0316` n `56` status `ready` deltaP `2.0253` edge `70.4958` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `182.4175` n `56` status `ready` deltaP `3.7639` edge `15.185` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.1704` n `56` status `ready` deltaP `65.625` edge `4.8267` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.5226` n `56` status `ready` deltaP `63.3681` edge `4.1211` maxDD `0.0`
- `market_context_high->equity_24h` score `25.8749` n `56` status `ready` deltaP `34.8958` edge `1.9236` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.7936` n `56` status `ready` deltaP `51.0235` edge `1.7013` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.9638` n `56` status `ready` deltaP `46.5592` edge `1.3289` maxDD `-3.385`
- `market_context_high->commodity_24h` score `9.0112` n `56` status `ready` deltaP `41.5922` edge `0.566` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.508` n `56` status `ready` deltaP `34.669` edge `0.4224` maxDD `-1.229`
- `market_context_high->index_24h` score `5.5561` n `56` status `ready` deltaP `35.4167` edge `0.2269` maxDD `0.0`
- `market_context_high->index_4h` score `1.9539` n `56` status `ready` deltaP `20.3397` edge `0.0549` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7321` n `56` status `ready` deltaP `9.7091` edge `0.2817` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.4057` n `56` status `ready` deltaP `8.2121` edge `0.2252` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.0594` n `56` status `ready` deltaP `11.3894` edge `0.0886` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3167` n `56` status `ready` deltaP `10.1475` edge `0.0013` maxDD `-0.2674`
- `market_context_high->commodity_1h` score `-0.2244` n `56` status `ready` deltaP `3.8815` edge `0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.235` n `56` status `ready` deltaP `3.101` edge `0.0048` maxDD `-0.2714`
- `market_context_high->fx_4h` score `-0.5028` n `56` status `ready` deltaP `5.6402` edge `-0.009` maxDD `-1.3071`
- `market_context_high->equity_1h` score `-0.6026` n `56` status `ready` deltaP `1.604` edge `0.023` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6556` n `56` status `ready` deltaP `11.6319` edge `0.0181` maxDD `-5.0429`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
