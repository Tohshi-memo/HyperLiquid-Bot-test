# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T19:22:42.371155+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9260`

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

- `market_context_high->unknown_24h` score `904.8626` n `48` status `ready` deltaP `3.9931` edge `75.3786` maxDD `0.0`
- `news_risk_high->unknown_4h` score `756.2227` n `39` status `ready` deltaP `2.2162` edge `63.011` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `391.6891` n `48` status `ready` deltaP `9.9085` edge `32.5747` maxDD `0.0`
- `market_context_high->unknown_1h` score `158.7973` n `48` status `ready` deltaP `3.0689` edge `13.2197` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `146.3824` n `39` status `ready` deltaP `-3.6992` edge `12.2329` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.7432` n `48` status `ready` deltaP `33.6806` edge `1.1534` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.1023` n `48` status `ready` deltaP `29.5139` edge `1.1842` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.8116` n `48` status `ready` deltaP `20.1389` edge `0.8173` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.132` n `39` status `ready` deltaP `35.9509` edge `0.3163` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6045` n `48` status `ready` deltaP `31.6565` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2605` n `48` status `ready` deltaP `31.5972` edge `0.1037` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2552` n `48` status `ready` deltaP `23.6111` edge `0.186` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.224` n `48` status `ready` deltaP `19.6646` edge `0.0765` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.8654` n `39` status `ready` deltaP `22.7095` edge `0.0382` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.5486` n `48` status `ready` deltaP `20.6598` edge `0.0285` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.3992` n `48` status `ready` deltaP `14.1592` edge `0.0648` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.1606` n `48` status `ready` deltaP `7.4187` edge `0.1337` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8186` n `39` status `ready` deltaP `15.4042` edge `0.0354` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6953` n `48` status `ready` deltaP `15.9306` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
