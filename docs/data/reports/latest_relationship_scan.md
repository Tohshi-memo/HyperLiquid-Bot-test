# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T16:07:30.662768+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12710`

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

- `news_risk_high->unknown_24h` score `1070.7335` n `32` status `ready` deltaP `9.3588` edge `89.1654` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8093` n `74` status `ready` deltaP `-3.3581` edge `1.7841` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5593` n `32` status `ready` deltaP `42.4502` edge `0.1092` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.259` n `32` status `ready` deltaP `42.8076` edge `-0.0138` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6027` n `32` status `ready` deltaP `32.8964` edge `0.0229` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.2277` n `74` status `ready` deltaP `21.8441` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6879` n `74` status `ready` deltaP `16.6735` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.2688` n `128` status `ready` deltaP `13.877` edge `0.0329` maxDD `-1.2412`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `7.3677` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.1169` n `128` status `ready` deltaP `6.8701` edge `0.0634` maxDD `-3.6233`
- `market_context_high->equity_24h` score `-0.1694` n `128` status `ready` deltaP `8.0725` edge `0.3451` maxDD `-17.9846`
- `news_risk_high->index_1h` score `-0.2469` n `74` status `ready` deltaP `-0.4572` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2593` n `74` status `ready` deltaP `5.2517` edge `0.0303` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3506` n `132` status `ready` deltaP `4.1327` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4387` n `132` status `ready` deltaP `2.2455` edge `0.0008` maxDD `-0.7607`
- `market_context_high->commodity_4h` score `-0.5405` n `128` status `ready` deltaP `9.6037` edge `-0.0024` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6387` n `74` status `ready` deltaP `2.2577` edge `-0.0019` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.7177` n `128` status `ready` deltaP `0.4763` edge `0.0105` maxDD `-0.7887`
- `market_context_high->fx_1h` score `-0.7517` n `132` status `ready` deltaP `-1.3655` edge `-0.0024` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
