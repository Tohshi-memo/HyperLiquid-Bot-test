# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T13:07:31.223450+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3921`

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

- `market_context_high->unknown_4h` score `685.9594` n `62` status `ready` deltaP `2.1981` edge `57.1553` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `56.0653` n `62` status `ready` deltaP `62.3264` edge `4.2566` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `46.0722` n `62` status `ready` deltaP `55.1803` edge `3.5121` maxDD `-1.916`
- `market_context_high->equity_24h` score `23.1318` n `62` status `ready` deltaP `31.5972` edge `1.717` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8995` n `62` status `ready` deltaP `50.4475` edge `1.5473` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `15.7581` n `62` status `ready` deltaP `38.3557` edge `1.1642` maxDD `-6.5386`
- `market_context_high->commodity_24h` score `8.3024` n `62` status `ready` deltaP `40.3674` edge `0.5151` maxDD `-3.3879`
- `market_context_high->equity_4h` score `6.7053` n `62` status `ready` deltaP `32.0909` edge `0.3727` maxDD `-1.229`
- `market_context_high->index_24h` score `5.0486` n `62` status `ready` deltaP `32.1181` edge `0.2066` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.1148` n `62` status `ready` deltaP `12.2899` edge `0.302` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.6958` n `62` status `ready` deltaP `17.9682` edge `0.0492` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5342` n `62` status `ready` deltaP `8.615` edge `0.239` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.7228` n `62` status `ready` deltaP `8.2317` edge `0.0816` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.4498` n `62` status `ready` deltaP `12.5555` edge `0.0023` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0179` n `62` status `ready` deltaP `5.7852` edge `0.005` maxDD `-0.2714`
- `market_context_high->fx_4h` score `-0.1639` n `62` status `ready` deltaP `9.4758` edge `-0.0063` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1866` n `62` status `ready` deltaP `4.4572` edge `0.0025` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3459` n `62` status `ready` deltaP `3.9888` edge `0.0285` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.5205` n `62` status `ready` deltaP `13.3456` edge `0.024` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7921` n `62` status `ready` deltaP `-16.4732` edge `-0.0434` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
