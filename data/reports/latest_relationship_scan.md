# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T22:07:34.302322+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8380`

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

- `market_context_high->unknown_4h` score `31.5512` n `95` status `ready` deltaP `1.4008` edge `2.6266` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.9527` n `80` status `ready` deltaP `30.7292` edge `0.0412` maxDD `0.0`
- `market_context_high->equity_24h` score `2.2264` n `80` status `ready` deltaP `13.125` edge `0.1177` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6113` n `80` status `ready` deltaP `10.5208` edge `0.0335` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2848` n `107` status `ready` deltaP `7.8712` edge `-0.0004` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0578` n `80` status `ready` deltaP `10.1389` edge `0.0136` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.5367` n `107` status `ready` deltaP `-1.4788` edge `-0.0028` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6949` n `107` status `ready` deltaP `-5.0674` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.726` n `95` status `ready` deltaP `-3.3505` edge `0.0034` maxDD `-0.5983`
- `market_context_high->metal_1h` score `-0.8564` n `107` status `ready` deltaP `-6.1111` edge `-0.0066` maxDD `-0.9963`
- `market_context_high->fx_4h` score `-0.9952` n `95` status `ready` deltaP `-0.6209` edge `-0.0078` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.1808` n `107` status `ready` deltaP `-4.1734` edge `-0.0305` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.3879` n `95` status `ready` deltaP `-4.5988` edge `0.0564` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4471` n `80` status `ready` deltaP `1.6667` edge `-0.0919` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6114` n `95` status `ready` deltaP `-15.4012` edge `0.0306` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8921` n `95` status `ready` deltaP `-11.0959` edge `0.0062` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.1682` n `107` status `ready` deltaP `-8.9918` edge `-0.0192` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5069` n `95` status `ready` deltaP `4.562` edge `0.1253` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.3397` n `107` status `ready` deltaP `-12.3902` edge `-0.0892` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.8266` n `95` status `ready` deltaP `-11.7426` edge `-0.254` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
