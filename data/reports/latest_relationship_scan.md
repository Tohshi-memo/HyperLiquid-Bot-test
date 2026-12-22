# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T17:53:07.104236+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8557`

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

- `market_context_high->metal_24h` score `0.1313` n `104` status `ready` deltaP `7.8259` edge `0.0499` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6462` n `115` status `ready` deltaP `-3.6995` edge `-0.0079` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8162` n `109` status `ready` deltaP `2.7453` edge `0.0028` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9743` n `109` status `ready` deltaP `5.3787` edge `-0.0161` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1027` n `115` status `ready` deltaP `-1.0049` edge `-0.0059` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1421` n `109` status `ready` deltaP `4.741` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3273` n `115` status `ready` deltaP `-7.8118` edge `-0.007` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3705` n `109` status `ready` deltaP `-9.9239` edge `-0.0058` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.3107` n `115` status `ready` deltaP `-6.0726` edge `-0.0891` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-2.4174` n `104` status `ready` deltaP `-6.0096` edge `-0.17` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0179` n `109` status `ready` deltaP `-13.7489` edge `-0.0984` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6043` n `104` status `ready` deltaP `1.6159` edge `-0.0086` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-3.84` n `115` status `ready` deltaP `-14.4624` edge `-0.0786` maxDD `-6.2655`
- `market_context_high->crypto_alt_4h` score `-3.8418` n `109` status `ready` deltaP `-1.8363` edge `-0.1726` maxDD `-18.6158`
- `market_context_high->crypto_major_1h` score `-4.335` n `115` status `ready` deltaP `-8.71` edge `-0.0988` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.4161` n `104` status `ready` deltaP `-20.9402` edge `-0.0763` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.7319` n `109` status `ready` deltaP `1.9943` edge `-0.1491` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.7143` n `104` status `ready` deltaP `-25.1336` edge `-0.8572` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.6408` n `104` status `ready` deltaP `-20.4995` edge `-1.2678` maxDD `-90.5997`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
