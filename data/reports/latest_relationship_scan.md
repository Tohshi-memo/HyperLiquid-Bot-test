# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T02:37:32.435684+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8962`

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

- `market_context_high->commodity_24h` score `2.9845` n `66` status `ready` deltaP `33.207` edge `0.0469` maxDD `-1.2321`
- `market_context_high->equity_24h` score `2.2939` n `66` status `ready` deltaP `15.4988` edge `0.1075` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6628` n `66` status `ready` deltaP `14.8517` edge `0.0098` maxDD `-0.2402`
- `market_context_high->index_24h` score `0.4472` n `66` status `ready` deltaP `12.8946` edge `0.004` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3031` n `92` status `ready` deltaP `9.2554` edge `0.0004` maxDD `-0.1927`
- `market_context_high->fx_4h` score `0.0461` n `81` status `ready` deltaP `5.5254` edge `0.0066` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3403` n `92` status `ready` deltaP `-1.0479` edge `0.0096` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5555` n `92` status `ready` deltaP `-1.087` edge `-0.0061` maxDD `-0.6293`
- `market_context_high->index_1h` score `-0.5911` n `92` status `ready` deltaP `-3.0721` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8451` n `66` status `ready` deltaP `4.214` edge `-0.0317` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.1364` n `81` status `ready` deltaP `-2.1417` edge `-0.0068` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2024` n `92` status `ready` deltaP `-3.404` edge `-0.0384` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.0766` n `81` status `ready` deltaP `-22.4123` edge `0.0177` maxDD `-1.0946`
- `market_context_high->crypto_major_1h` score `-2.3376` n `92` status `ready` deltaP `-9.2945` edge `-0.0389` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.3852` n `81` status `ready` deltaP `-17.3987` edge `-0.015` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8627` n `81` status `ready` deltaP `-11.256` edge `-0.0883` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.5277` n `81` status `ready` deltaP `-5.7984` edge `-0.0647` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.613` n `92` status `ready` deltaP `-14.0979` edge `-0.1174` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.3889` n `81` status `ready` deltaP `-23.3571` edge `-0.4107` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.7475` n `66` status `ready` deltaP `-29.0404` edge `-0.4347` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
