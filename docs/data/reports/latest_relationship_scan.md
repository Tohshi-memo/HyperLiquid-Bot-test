# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T03:52:25.998294+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7828`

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

- `market_context_high->unknown_4h` score `170.0592` n `116` status `ready` deltaP `0.7149` edge `14.1735` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.011` n `116` status `ready` deltaP `29.7594` edge `0.2282` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.339` n `116` status `ready` deltaP `10.5307` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1678` n `116` status `ready` deltaP `7.6167` edge `-0.0013` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3438` n `116` status `ready` deltaP `16.098` edge `0.0283` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6454` n `116` status `ready` deltaP `-4.0419` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6747` n `116` status `ready` deltaP `-3.2934` edge `-0.0084` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8541` n `116` status `ready` deltaP `-5.1724` edge `-0.0123` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8789` n `116` status `ready` deltaP `10.3553` edge `0.2954` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.221` n `116` status `ready` deltaP `-2.5759` edge `-0.0463` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2484` n `116` status `ready` deltaP `-2.7059` edge `-0.0333` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.6083` n `116` status `ready` deltaP `-4.6459` edge `0.0236` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6852` n `116` status `ready` deltaP `-13.1361` edge `0.0061` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0909` n `116` status `ready` deltaP `-13.1045` edge `-0.0059` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.373` n `116` status `ready` deltaP `-10.2975` edge `-0.0359` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.4242` n `116` status `ready` deltaP `-3.874` edge `-0.0813` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7582` n `116` status `ready` deltaP `-8.4349` edge `-0.0419` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.7238` n `116` status `ready` deltaP `-5.9806` edge `-0.2539` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.0385` n `116` status `ready` deltaP `0.5927` edge `-0.4875` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.5856` n `116` status `ready` deltaP `-3.2432` edge `-0.0261` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
