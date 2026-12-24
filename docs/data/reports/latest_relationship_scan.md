# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T17:52:31.983101+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_24h` score `-0.1052` n `120` status `ready` deltaP `8.2986` edge `0.0437` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2283` n `140` status `ready` deltaP `6.3944` edge `0.0068` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5059` n `140` status `ready` deltaP `1.1976` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6508` n `140` status `ready` deltaP `7.4216` edge `-0.002` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6746` n `140` status `ready` deltaP `4.7909` edge `0.0149` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.6892` n `140` status `ready` deltaP `-0.5988` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0633` n `140` status `ready` deltaP `-2.9513` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1129` n `140` status `ready` deltaP `-5.8014` edge `0.0037` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.7456` n `120` status `ready` deltaP `-9.0278` edge `-0.0115` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3973` n `140` status `ready` deltaP `-8.4582` edge `0.0063` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.7771` n `140` status `ready` deltaP `-4.2387` edge `-0.0218` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8368` n `140` status `ready` deltaP `6.0845` edge `-0.0969` maxDD `-17.9215`
- `market_context_high->commodity_24h` score `-2.9119` n `120` status `ready` deltaP `0.1736` edge `-0.0833` maxDD `-15.6275`
- `market_context_high->crypto_alt_4h` score `-3.3014` n `140` status `ready` deltaP `3.8197` edge `-0.0973` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.2591` n `120` status `ready` deltaP `-4.6181` edge `-0.0223` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6745` n `140` status `ready` deltaP `-5.9795` edge `-0.0829` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.3258` n `140` status `ready` deltaP `-4.769` edge `-0.0971` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.9623` n `120` status `ready` deltaP `-9.375` edge `-0.1722` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-21.4409` n `120` status `ready` deltaP `-23.4375` edge `-1.2361` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
