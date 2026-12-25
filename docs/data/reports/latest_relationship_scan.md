# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T10:07:43.954030+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `48.1056` n `34` status `ready` deltaP `1.2152` edge `4.0283` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `1.0439` n `34` status `ready` deltaP `14.5562` edge `0.0027` maxDD `-0.0197`
- `news_risk_high->metal_1h` score `0.6628` n `34` status `ready` deltaP `11.5622` edge `-0.0005` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.1945` n `34` status `ready` deltaP `7.3265` edge `0.0265` maxDD `-1.3663`
- `market_context_high->metal_24h` score `0.1567` n `140` status `ready` deltaP `10.822` edge `0.0487` maxDD `-3.6233`
- `news_risk_high->crypto_major_1h` score `-0.0815` n `34` status `ready` deltaP `7.7228` edge `0.0009` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3739` n `140` status `ready` deltaP `3.9992` edge `0.0041` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4195` n `140` status `ready` deltaP `2.8443` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6388` n `140` status `ready` deltaP `7.8789` edge `-0.0035` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6485` n `140` status `ready` deltaP `-0.1497` edge `-0.0019` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0111` n `140` status `ready` deltaP `-1.9034` edge `-0.0104` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0533` n `140` status `ready` deltaP `-4.5819` edge `0.0032` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0679` n `140` status `ready` deltaP `-1.0018` edge `0.0031` maxDD `-2.3332`
- `market_context_high->index_24h` score `-1.0871` n `140` status `ready` deltaP `0.1708` edge `0.0116` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6451` n `140` status `ready` deltaP `-0.1045` edge `-0.0021` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.7286` n `34` status `ready` deltaP `-12.4076` edge `-0.0075` maxDD `-0.3065`
- `market_context_high->equity_4h` score `-2.5054` n `140` status `ready` deltaP `-8.0009` edge `-0.0106` maxDD `-12.5811`
- `news_risk_high->index_1h` score `-2.5374` n `34` status `ready` deltaP `-26.5675` edge `-0.0068` maxDD `-0.2026`
- `market_context_high->equity_1h` score `-2.788` n `140` status `ready` deltaP `-3.9393` edge `-0.0247` maxDD `-9.1761`
- `news_risk_high->equity_1h` score `-2.821` n `34` status `ready` deltaP `-19.4435` edge `-0.0481` maxDD `-1.2556`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
