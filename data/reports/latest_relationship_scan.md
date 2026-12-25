# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T11:22:50.718085+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_1h` score `34.4799` n `37` status `ready` deltaP `-0.2063` edge `2.9023` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.8797` n `37` status `ready` deltaP `14.2742` edge `-0.0005` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.5644` n `37` status `ready` deltaP `10.0583` edge `0.0015` maxDD `-0.0549`
- `news_risk_high->crypto_alt_1h` score `0.5631` n `37` status `ready` deltaP `10.5155` edge `0.0525` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.384` n `37` status `ready` deltaP `10.3739` edge `0.0429` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2572` n `140` status `ready` deltaP `11.6886` edge `0.0513` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3832` n `140` status `ready` deltaP `3.8495` edge `0.0039` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4515` n `140` status `ready` deltaP `2.2455` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.585` n `140` status `ready` deltaP `0.5988` edge `-0.0016` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5874` n `140` status `ready` deltaP `8.6411` edge `-0.002` maxDD `-2.8067`
- `market_context_high->commodity_1h` score `-1.001` n `140` status `ready` deltaP `-1.7537` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_24h` score `-1.0257` n `140` status `ready` deltaP `1.0373` edge `0.0137` maxDD `-1.5022`
- `market_context_high->index_4h` score `-1.0533` n `140` status `ready` deltaP `-4.5819` edge `0.0032` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0917` n `140` status `ready` deltaP `-1.4591` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6463` n `140` status `ready` deltaP `-0.1045` edge `-0.0022` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.7048` n `37` status `ready` deltaP `-12.1784` edge `-0.0067` maxDD `-0.334`
- `news_risk_high->index_1h` score `-2.0522` n `37` status `ready` deltaP `-20.7275` edge `-0.0053` maxDD `-0.2026`
- `news_risk_high->equity_1h` score `-2.3101` n `37` status `ready` deltaP `-14.5574` edge `-0.0381` maxDD `-1.2556`
- `market_context_high->equity_4h` score `-2.522` n `140` status `ready` deltaP `-8.3058` edge `-0.0107` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8431` n `140` status `ready` deltaP `-4.5381` edge `-0.0253` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
