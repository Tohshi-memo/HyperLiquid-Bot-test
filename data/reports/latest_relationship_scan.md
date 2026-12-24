# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T00:52:35.453183+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.0249` n `112` status `ready` deltaP `7.7381` edge `0.0594` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4667` n `141` status `ready` deltaP `3.0736` edge `0.0013` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7376` n `141` status `ready` deltaP `-2.2221` edge `-0.0049` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-0.9907` n `137` status `ready` deltaP `0.7254` edge `0.0021` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1292` n `137` status `ready` deltaP `5.6035` edge `-0.01` maxDD `-2.0501`
- `market_context_high->fx_4h` score `-1.6441` n `137` status `ready` deltaP `-0.4851` edge `0.0001` maxDD `-1.0435`
- `market_context_high->index_4h` score `-1.7721` n `137` status `ready` deltaP `-6.3423` edge `0.0023` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9062` n `141` status `ready` deltaP `-5.4614` edge `-0.0154` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.0483` n `112` status `ready` deltaP `-12.5992` edge `-0.0265` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-3.178` n `137` status `ready` deltaP `4.2783` edge `-0.1286` maxDD `-17.9215`
- `market_context_high->commodity_24h` score `-3.2262` n `112` status `ready` deltaP `-0.0744` edge `-0.0933` maxDD `-8.3374`
- `market_context_high->equity_1h` score `-3.6806` n `141` status `ready` deltaP `-8.2027` edge `-0.0556` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-3.9649` n `137` status `ready` deltaP `-9.35` edge `-0.01` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.2048` n `112` status `ready` deltaP `-4.4147` edge `-0.0221` maxDD `-5.2425`
- `market_context_high->crypto_alt_1h` score `-4.925` n `141` status `ready` deltaP `-6.6664` edge `-0.0992` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.784` n `137` status `ready` deltaP `1.2473` edge `-0.1389` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.0898` n `141` status `ready` deltaP `-8.534` edge `-0.1277` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.9559` n `112` status `ready` deltaP `-13.244` edge `-0.2723` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.1717` n `112` status `ready` deltaP `-24.6032` edge `-1.3585` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
