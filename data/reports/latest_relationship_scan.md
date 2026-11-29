# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T23:52:27.750500+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8220`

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

- `market_context_high->commodity_24h` score `2.6172` n `67` status `ready` deltaP `31.7371` edge `0.0451` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.2893` n `67` status `ready` deltaP `15.7702` edge `0.1053` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6661` n `67` status `ready` deltaP `15.2908` edge `0.0101` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4905` n `67` status `ready` deltaP `13.166` edge `0.0058` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3382` n `82` status `ready` deltaP `9.7342` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0299` n `82` status `ready` deltaP `5.4878` edge `0.0055` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.366` n `82` status `ready` deltaP `-1.0479` edge `0.0063` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3753` n `82` status `ready` deltaP `1.0698` edge `0.0006` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6543` n `82` status `ready` deltaP `-4.1076` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8071` n `67` status `ready` deltaP `4.7341` edge `-0.0303` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9962` n `82` status `ready` deltaP `-0.9146` edge `-0.0033` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2138` n `82` status `ready` deltaP `-3.8922` edge `-0.0366` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1719` n `82` status `ready` deltaP `-23.7805` edge `0.0146` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3161` n `82` status `ready` deltaP `-16.3109` edge `-0.0134` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7951` n `82` status `ready` deltaP `-10.9756` edge `-0.0815` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.92` n `82` status `ready` deltaP `-9.7561` edge `-0.0628` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.4438` n `82` status `ready` deltaP `-5.6402` edge `-0.055` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.9708` n `82` status `ready` deltaP `-14.4005` edge `-0.1452` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.254` n `82` status `ready` deltaP `-23.1708` edge `-0.4007` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.2958` n `67` status `ready` deltaP `-27.8192` edge `-0.4052` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
