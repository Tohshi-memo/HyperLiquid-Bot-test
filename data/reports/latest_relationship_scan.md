# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T01:22:28.770889+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5391`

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

- `news_risk_high->unknown_4h` score `935.1481` n `39` status `ready` deltaP `8.3138` edge `77.8808` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `548.0921` n `36` status `ready` deltaP `6.0659` edge `45.6339` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.9581` n `37` status `ready` deltaP `6.5383` edge `21.4721` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `250.3286` n `39` status `ready` deltaP `-1.6264` edge `20.8813` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.8547` n `39` status `ready` deltaP `9.934` edge `4.2721` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.5367` n `36` status `ready` deltaP `17.1095` edge `0.58` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.4229` n `36` status `ready` deltaP `15.8771` edge `0.4542` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.5246` n `37` status `ready` deltaP `27.023` edge `0.0513` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.5011` n `36` status `ready` deltaP `21.6108` edge `0.1062` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.317` n `36` status `ready` deltaP `20.0655` edge `0.097` maxDD `-1.348`
- `market_context_high->index_24h` score `2.2128` n `36` status `ready` deltaP `25.1011` edge `0.0416` maxDD `-0.2963`
- `market_context_high->equity_24h` score `1.8662` n `36` status `ready` deltaP `19.9066` edge `0.108` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3736` n `37` status `ready` deltaP `16.37` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2318` n `39` status `ready` deltaP `18.8986` edge `0.0108` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8332` n `39` status `ready` deltaP `14.9625` edge `0.0043` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7992` n `37` status `ready` deltaP `5.9534` edge `0.0592` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.629` n `39` status `ready` deltaP `19.2108` edge `-0.0212` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2515` n `39` status `ready` deltaP `8.3756` edge `0.0021` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1144` n `37` status `ready` deltaP `-9.9992` edge `0.1256` maxDD `-1.2215`
- `market_context_high->metal_4h` score `-0.1827` n `37` status `ready` deltaP `3.8605` edge `-0.0153` maxDD `-1.0417`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
