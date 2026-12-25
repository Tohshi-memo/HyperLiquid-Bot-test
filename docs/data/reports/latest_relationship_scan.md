# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T13:37:27.497106+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11738`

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

- `news_risk_high->unknown_1h` score `34.1451` n `37` status `ready` deltaP `-0.356` edge `2.8754` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.744` n `36` status `ready` deltaP `30.5048` edge `0.2185` maxDD `-1.4559`
- `news_risk_high->crypto_alt_4h` score `3.3892` n `36` status `ready` deltaP `21.3415` edge `0.188` maxDD `-1.4944`
- `news_risk_high->commodity_4h` score `1.7569` n `36` status `ready` deltaP `22.1206` edge `0.0352` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.6689` n `36` status `ready` deltaP `25.0678` edge `0.0016` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.8821` n `37` status `ready` deltaP `14.2742` edge `-0.0003` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.6138` n `37` status `ready` deltaP `10.8149` edge `0.057` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.5872` n `37` status `ready` deltaP `10.3577` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->fx_4h` score `0.4902` n `36` status `ready` deltaP `17.2765` edge `0.0009` maxDD `-0.2582`
- `news_risk_high->crypto_major_1h` score `0.4471` n `37` status `ready` deltaP `10.6733` edge `0.049` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.3107` n `140` status `ready` deltaP `11.8619` edge `0.0546` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3817` n `140` status `ready` deltaP `3.8495` edge `0.0041` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4429` n `140` status `ready` deltaP `2.3952` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5521` n `140` status `ready` deltaP `8.946` edge `0.0005` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5622` n `140` status `ready` deltaP `0.8982` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.9157` n `140` status `ready` deltaP `2.5971` edge `0.0174` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.0244` n `140` status `ready` deltaP `-2.0531` edge `-0.0111` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0479` n `140` status `ready` deltaP `-4.5819` edge `0.0039` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.117` n `140` status `ready` deltaP `-1.9164` edge `0.0029` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6571` n `140` status `ready` deltaP `-0.1045` edge `-0.0031` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
