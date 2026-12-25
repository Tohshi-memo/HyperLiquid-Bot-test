# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T11:52:31.915771+00:00`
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

- `news_risk_high->unknown_1h` score `34.4978` n `37` status `ready` deltaP `-0.0566` edge `2.9028` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.7244` n `30` status `ready` deltaP `34.4918` edge `0.2531` maxDD `-0.1479`
- `news_risk_high->crypto_alt_4h` score `4.416` n `30` status `ready` deltaP `22.5508` edge `0.2581` maxDD `-0.9018`
- `news_risk_high->fx_4h` score `2.2423` n `30` status `ready` deltaP `30.6098` edge `0.0084` maxDD `-0.0485`
- `news_risk_high->metal_4h` score `1.3583` n `30` status `ready` deltaP `21.6362` edge `-0.0014` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.8809` n `37` status `ready` deltaP `14.2742` edge `-0.0004` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.581` n `37` status `ready` deltaP `10.6652` edge `0.0538` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `0.5722` n `30` status `ready` deltaP `14.8984` edge `0.0103` maxDD `-0.2346`
- `news_risk_high->fx_1h` score `0.5644` n `37` status `ready` deltaP `10.0583` edge `0.0015` maxDD `-0.0549`
- `news_risk_high->crypto_major_1h` score `0.4237` n `37` status `ready` deltaP `10.6733` edge `0.046` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2831` n `140` status `ready` deltaP `11.8619` edge `0.0523` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3824` n `140` status `ready` deltaP `3.8495` edge `0.004` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4678` n `140` status `ready` deltaP `1.9461` edge `-0.0006` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5638` n `140` status `ready` deltaP `8.946` edge `-0.001` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.585` n `140` status `ready` deltaP `0.5988` edge `-0.0016` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-0.9924` n `140` status `ready` deltaP `-1.604` edge `-0.01` maxDD `-2.19`
- `market_context_high->index_24h` score `-1.0014` n `140` status `ready` deltaP `1.384` edge `0.0145` maxDD `-1.5022`
- `market_context_high->index_4h` score `-1.0533` n `140` status `ready` deltaP `-4.5819` edge `0.0032` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0917` n `140` status `ready` deltaP `-1.4591` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6487` n `140` status `ready` deltaP `-0.1045` edge `-0.0024` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
