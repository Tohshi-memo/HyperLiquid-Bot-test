# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T01:52:29.123757+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `352.7863` n `107` status `ready` deltaP `1.7893` edge `29.3936` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `10.9566` n `107` status `ready` deltaP `20.2703` edge `2.084` maxDD `-50.155`
- `market_context_high->equity_24h` score `9.4638` n `107` status `ready` deltaP `19.9799` edge `0.6751` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.7666` n `107` status `ready` deltaP `40.6947` edge `0.3016` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `4.7267` n `107` status `ready` deltaP `20.7288` edge `0.8767` maxDD `-21.3789`
- `market_context_high->index_24h` score `2.7565` n `107` status `ready` deltaP `22.0227` edge `0.0959` maxDD `-0.041`
- `market_context_high->fx_1h` score `0.4371` n `107` status `ready` deltaP `12.358` edge `0.002` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `-0.1614` n `107` status `ready` deltaP `2.0454` edge `0.1556` maxDD `-12.5273`
- `market_context_high->fx_24h` score `-0.2081` n `107` status `ready` deltaP `16.3843` edge `0.0438` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.233` n `107` status `ready` deltaP `6.1075` edge `0.0004` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3131` n `107` status `ready` deltaP `2.1909` edge `0.0014` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-0.522` n `107` status `ready` deltaP `0.2622` edge `0.1297` maxDD `-6.5367`
- `market_context_high->crypto_alt_4h` score `-0.6174` n `107` status `ready` deltaP `8.9839` edge `0.5251` maxDD `-41.7989`
- `market_context_high->index_1h` score `-0.6769` n `107` status `ready` deltaP `-5.3668` edge `0.0002` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8605` n `107` status `ready` deltaP `-2.9006` edge `0.0436` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9398` n `107` status `ready` deltaP `-3.2388` edge `-0.0061` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.2638` n `107` status `ready` deltaP `-2.6275` edge `0.0936` maxDD `-15.3818`
- `market_context_high->metal_1h` score `-1.6215` n `107` status `ready` deltaP `-8.656` edge `-0.0147` maxDD `-1.0176`
- `market_context_high->index_4h` score `-1.6514` n `107` status `ready` deltaP `-10.3032` edge `0.0184` maxDD `-0.9143`
- `market_context_high->metal_4h` score `-2.8071` n `107` status `ready` deltaP `-15.4533` edge `-0.0377` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
