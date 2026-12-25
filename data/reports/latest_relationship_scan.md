# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T12:22:30.723297+00:00`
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

- `news_risk_high->unknown_1h` score `34.4895` n `37` status `ready` deltaP `-0.2063` edge `2.9031` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.9605` n `32` status `ready` deltaP `34.9085` edge `0.27` maxDD `-0.1479`
- `news_risk_high->crypto_alt_4h` score `4.4655` n `32` status `ready` deltaP `24.0091` edge `0.2525` maxDD `-0.9018`
- `news_risk_high->metal_4h` score `1.4614` n `32` status `ready` deltaP `22.7896` edge `-0.0005` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.1725` n `32` status `ready` deltaP `17.6067` edge `0.0166` maxDD `-0.2346`
- `news_risk_high->fx_4h` score `1.1069` n `32` status `ready` deltaP `25.6098` edge `0.0059` maxDD `-0.1112`
- `news_risk_high->metal_1h` score `0.8678` n `37` status `ready` deltaP `14.1245` edge `-0.0005` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.567` n `37` status `ready` deltaP `10.5155` edge `0.053` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.5632` n `37` status `ready` deltaP `10.0583` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->crypto_major_1h` score `0.4011` n `37` status `ready` deltaP `10.3739` edge `0.0451` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2915` n `140` status `ready` deltaP `11.8619` edge `0.053` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.391` n `140` status `ready` deltaP `3.6998` edge `0.0039` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.467` n `140` status `ready` deltaP `1.9461` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5599` n `140` status `ready` deltaP `8.946` edge `-0.0005` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5862` n `140` status `ready` deltaP `0.5988` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.9764` n `140` status `ready` deltaP `1.7306` edge `0.0154` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-0.9948` n `140` status `ready` deltaP `-1.604` edge `-0.0103` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0526` n `140` status `ready` deltaP `-4.5819` edge `0.0033` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1091` n `140` status `ready` deltaP `-1.764` edge `0.0029` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6511` n `140` status `ready` deltaP `-0.1045` edge `-0.0026` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
