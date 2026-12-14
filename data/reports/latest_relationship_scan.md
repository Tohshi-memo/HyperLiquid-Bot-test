# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T05:37:30.881735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_4h` score `721.8562` n `39` status `ready` deltaP `-0.3752` edge `60.1644` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `554.6032` n `44` status `ready` deltaP `3.125` edge `46.1961` maxDD `0.0`
- `market_context_high->unknown_4h` score `357.3226` n `48` status `ready` deltaP `7.3171` edge `29.7281` maxDD `0.0`
- `market_context_high->unknown_1h` score `93.5414` n `48` status `ready` deltaP `2.4701` edge `7.7857` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.3486` n `44` status `ready` deltaP `31.692` edge `1.1041` maxDD `-1.2397`
- `market_context_high->crypto_major_24h` score `14.0086` n `44` status `ready` deltaP `26.1048` edge `1.0249` maxDD `-1.1903`
- `market_context_high->equity_24h` score `13.7228` n `44` status `ready` deltaP `29.4981` edge `0.9663` maxDD `-1.2175`
- `market_context_high->metal_24h` score `3.889` n `44` status `ready` deltaP `29.356` edge `0.1754` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.7467` n `44` status `ready` deltaP `31.9128` edge `0.1044` maxDD `-0.0605`
- `market_context_high->fx_4h` score `2.3708` n `48` status `ready` deltaP `29.065` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.085` n `48` status `ready` deltaP `18.9024` edge `0.07` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7264` n `39` status `ready` deltaP `21.9473` edge `0.0317` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.229` n `48` status `ready` deltaP `13.261` edge `0.0566` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0951` n `39` status `ready` deltaP `17.6908` edge `0.0556` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.8818` n `48` status `ready` deltaP `6.1992` edge `0.1186` maxDD `-3.5821`
- `market_context_high->fx_24h` score `0.8356` n `44` status `ready` deltaP `19.0815` edge `0.0171` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8272` n `39` status `ready` deltaP `14.9625` edge `0.0038` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7933` n `48` status `ready` deltaP `1.7277` edge `0.3557` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6112` n `48` status `ready` deltaP `14.4336` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4635` n `48` status `ready` deltaP `4.3039` edge `0.0986` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
