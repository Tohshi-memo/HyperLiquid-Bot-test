# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T06:52:39.554428+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8505`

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

- `news_risk_high->unknown_4h` score `758.7065` n `39` status `ready` deltaP `2.0638` edge `63.219` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `691.5085` n `37` status `ready` deltaP `4.8611` edge `57.5933` maxDD `0.0`
- `market_context_high->unknown_4h` score `480.0869` n `37` status `ready` deltaP `9.7561` edge `39.9422` maxDD `0.0`
- `market_context_high->unknown_1h` score `248.1404` n `37` status `ready` deltaP `4.9078` edge `20.6527` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `41.7027` n `39` status `ready` deltaP `-2.8312` edge `3.5038` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `19.1835` n `37` status `ready` deltaP `36.4396` edge `1.4217` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.1941` n `37` status `ready` deltaP `39.7851` edge `1.2557` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.759` n `37` status `ready` deltaP `30.8606` edge `1.2519` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9566` n `39` status `ready` deltaP `43.5898` edge `0.3711` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1354` n `37` status `ready` deltaP `42.8116` edge `0.1411` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.1451` n `37` status `ready` deltaP `22.2083` edge `0.0733` maxDD `-2.0741`
- `market_context_high->fx_4h` score `2.0336` n `37` status `ready` deltaP `26.2443` edge `0.0158` maxDD `-0.0372`
- `market_context_high->metal_24h` score `1.8379` n `37` status `ready` deltaP `14.94` edge `0.1903` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6241` n `39` status `ready` deltaP `20.7278` edge `0.0313` maxDD `-0.0649`
- `market_context_high->commodity_24h` score `1.3493` n `37` status `ready` deltaP `23.4235` edge `0.1576` maxDD `-6.928`
- `market_context_high->metal_4h` score `1.1663` n `37` status `ready` deltaP `16.5005` edge `0.0617` maxDD `-0.108`
- `news_risk_high->fx_4h` score `0.9979` n `39` status `ready` deltaP `17.0967` edge `0.0038` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8717` n `39` status `ready` deltaP `15.4042` edge `0.0422` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.8422` n `37` status `ready` deltaP `14.3957` edge `0.0114` maxDD `-0.3081`
- `news_risk_high->metal_1h` score `0.4314` n `39` status `ready` deltaP `11.0702` edge `0.0072` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
