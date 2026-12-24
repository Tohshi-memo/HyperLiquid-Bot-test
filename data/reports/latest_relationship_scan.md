# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T16:37:36.040162+00:00`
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

- `market_context_high->metal_1h` score `-0.2664` n `140` status `ready` deltaP `5.7956` edge `0.0059` maxDD `-0.9622`
- `market_context_high->metal_24h` score `-0.3183` n `115` status `ready` deltaP `7.2102` edge `0.0332` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.5332` n `140` status `ready` deltaP `0.7485` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6745` n `140` status `ready` deltaP `7.1167` edge `-0.003` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6904` n `140` status `ready` deltaP `-0.5988` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7132` n `140` status `ready` deltaP `4.3336` edge `0.013` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0633` n `140` status `ready` deltaP `-2.9513` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1168` n `140` status `ready` deltaP `-5.8014` edge `0.0032` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.9023` n `115` status `ready` deltaP `-11.2017` edge `-0.0171` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->commodity_24h` score `-2.348` n `115` status `ready` deltaP `1.8267` edge `-0.0718` maxDD `-13.3127`
- `market_context_high->equity_4h` score `-2.3911` n `140` status `ready` deltaP `-8.4582` edge `0.0071` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.8087` n `140` status `ready` deltaP `6.0845` edge `-0.0933` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.8358` n `140` status `ready` deltaP `-4.6878` edge `-0.0237` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.3154` n `140` status `ready` deltaP `3.8197` edge `-0.0991` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.4747` n `115` status `ready` deltaP `-6.7134` edge `-0.0263` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8124` n `140` status `ready` deltaP `-6.4286` edge `-0.0914` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4578` n `140` status `ready` deltaP `-5.2181` edge `-0.1051` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.6705` n `115` status `ready` deltaP `-11.73` edge `-0.2473` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.074` n `115` status `ready` deltaP `-25.8227` edge `-1.3942` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
