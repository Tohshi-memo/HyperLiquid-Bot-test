# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T05:07:31.911817+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.2398` n `109` status `ready` deltaP `7.5274` edge `0.0293` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-1.1943` n `120` status `ready` deltaP `4.3191` edge `0.0009` maxDD `-0.671`
- `market_context_high->commodity_4h` score `-1.2001` n `120` status `ready` deltaP `3.4553` edge `-0.0154` maxDD `-0.9449`
- `market_context_high->metal_1h` score `-1.2125` n `123` status `ready` deltaP `-2.1177` edge `-0.0053` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.4872` n `120` status `ready` deltaP `-11.0976` edge `-0.011` maxDD `-0.7882`
- `market_context_high->index_1h` score `-1.9085` n `123` status `ready` deltaP `-11.5744` edge `-0.0113` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.0712` n `120` status `ready` deltaP `-3.0284` edge `-0.0172` maxDD `-2.4838`
- `market_context_high->commodity_24h` score `-2.9577` n `109` status `ready` deltaP `-4.1571` edge `-0.1189` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3597` n `123` status `ready` deltaP `-8.7508` edge `-0.1248` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-3.647` n `120` status `ready` deltaP `-14.5732` edge `-0.1286` maxDD `-11.3452`
- `market_context_high->index_24h` score `-3.6803` n `109` status `ready` deltaP `-15.4626` edge `-0.0515` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9717` n `109` status `ready` deltaP `-2.241` edge `-0.0135` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.5472` n `120` status `ready` deltaP `-0.2439` edge `-0.2395` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.0805` n `123` status `ready` deltaP `-17.9056` edge `-0.1086` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4838` n `123` status `ready` deltaP `-11.7241` edge `-0.1532` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-6.8039` n `120` status `ready` deltaP `-2.9472` edge `-0.2194` maxDD `-20.2353`
- `market_context_high->equity_24h` score `-15.178` n `109` status `ready` deltaP `-19.4795` edge `-0.6002` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.5198` n `109` status `ready` deltaP `-26.072` edge `-1.5613` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
