# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T04:07:30.301980+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11064`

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

- `market_context_high->unknown_24h` score `543.2526` n `31` status `ready` deltaP `3.2929` edge `45.2491` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `75.2902` n `49` status `ready` deltaP `45.0041` edge `6.0858` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `61.4967` n `49` status `ready` deltaP `37.6083` edge `4.874` maxDD `0.0`
- `news_risk_high->unknown_1h` score `28.8524` n `49` status `ready` deltaP `2.166` edge `2.4053` maxDD `-0.5632`
- `market_context_high->equity_24h` score `28.8207` n `31` status `ready` deltaP `45.7539` edge `2.0967` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `22.7951` n `31` status `ready` deltaP `34.3825` edge `1.6774` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.4087` n `31` status `ready` deltaP `54.2683` edge `1.5056` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.4552` n `31` status `ready` deltaP `2.8718` edge `1.5293` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.582` n `49` status `ready` deltaP `39.6315` edge `1.0515` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2433` n `49` status `ready` deltaP `33.8601` edge `1.0147` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `13.3061` n `31` status `ready` deltaP `15.6426` edge `1.2512` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.741` n `49` status `ready` deltaP `30.8113` edge `0.7693` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1737` n `31` status `ready` deltaP `31.8647` edge `0.6861` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.8734` n `49` status `ready` deltaP `54.9783` edge `0.2105` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3657` n `49` status `ready` deltaP `33.9547` edge `0.2697` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.184` n `49` status `ready` deltaP `44.523` edge `0.1494` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0192` n `31` status `ready` deltaP `17.2107` edge `0.3322` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1024` n `49` status `ready` deltaP `44.4033` edge `0.0648` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2` n `31` status `ready` deltaP `26.8798` edge `0.1262` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.8236` n `31` status `ready` deltaP `19.2417` edge `0.1594` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
