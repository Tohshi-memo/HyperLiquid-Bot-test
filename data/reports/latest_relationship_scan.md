# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T16:22:36.592907+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `902.9137` n `48` status `ready` deltaP `3.6458` edge `75.2185` maxDD `0.0`
- `news_risk_high->unknown_4h` score `758.098` n `39` status `ready` deltaP `0.9967` edge `63.1754` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `393.5643` n `48` status `ready` deltaP `8.689` edge `32.7391` maxDD `0.0`
- `news_risk_high->unknown_24h` score `269.8362` n `36` status `ready` deltaP `-4.6875` edge `22.5273` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `166.9105` n `48` status `ready` deltaP `2.9192` edge `13.8968` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.0329` n `48` status `ready` deltaP `31.5972` edge `1.1081` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.1453` n `48` status `ready` deltaP `27.4305` edge `1.0754` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.2721` n `36` status `ready` deltaP `42.7083` edge `0.3321` maxDD `-0.1981`
- `market_context_high->crypto_major_24h` score `6.7483` n `48` status `ready` deltaP `19.7916` edge `0.8115` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4548` n `48` status `ready` deltaP `29.9796` edge `0.026` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1202` n `48` status `ready` deltaP `29.5139` edge `0.0996` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1054` n `48` status `ready` deltaP `23.2639` edge `0.1691` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9469` n `48` status `ready` deltaP `17.8354` edge `0.0656` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5883` n `39` status `ready` deltaP `20.8803` edge `0.0273` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.3207` n `48` status `ready` deltaP `18.5764` edge `0.0234` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.2697` n `48` status `ready` deltaP `13.5604` edge `0.058` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9111` n `39` status `ready` deltaP `15.8771` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8901` n `39` status `ready` deltaP `16.014` edge `0.0405` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.7522` n `48` status `ready` deltaP `6.1992` edge `0.1078` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6704` n `48` status `ready` deltaP `15.4815` edge `0.0045` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
