# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T03:52:33.593274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->metal_24h` score `-0.3405` n `109` status `ready` deltaP `6.6594` edge `0.0267` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7398` n `123` status `ready` deltaP `-4.6212` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8619` n `115` status `ready` deltaP `5.8391` edge `-0.0098` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9611` n `115` status `ready` deltaP `6.6741` edge `0.0027` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.2604` n `123` status `ready` deltaP `-2.5668` edge `-0.0063` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7115` n `115` status `ready` deltaP `-1.1519` edge `-0.0092` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.8702` n `123` status `ready` deltaP `-11.1253` edge `-0.0111` maxDD `-0.9799`
- `market_context_high->index_4h` score `-2.053` n `115` status `ready` deltaP `-9.1411` edge `-0.0064` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0057` n `109` status `ready` deltaP `-4.1571` edge `-0.1229` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0115` n `115` status `ready` deltaP `-13.5963` edge `-0.0986` maxDD `-7.748`
- `market_context_high->crypto_alt_1h` score `-3.3293` n `123` status `ready` deltaP `-8.4514` edge `-0.1229` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.7834` n `109` status `ready` deltaP `-16.3306` edge `-0.0543` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9573` n `109` status `ready` deltaP `-2.241` edge `-0.0123` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.1025` n `115` status `ready` deltaP `2.0387` edge `-0.1977` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.1164` n `123` status `ready` deltaP `-18.205` edge `-0.1096` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.0366` n `115` status `ready` deltaP `-0.9544` edge `-0.188` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.521` n `123` status `ready` deltaP `-12.0235` edge `-0.1543` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-15.7526` n `109` status `ready` deltaP `-20.3475` edge `-0.6423` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4418` n `109` status `ready` deltaP `-26.072` edge `-1.5513` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
