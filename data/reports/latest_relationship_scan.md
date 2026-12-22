# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T01:52:31.191846+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.2565` n `103` status `ready` deltaP `5.3786` edge `0.0339` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.4376` n `109` status `ready` deltaP `-1.6563` edge `0.0014` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.445` n `109` status `ready` deltaP `8.2751` edge `0.0087` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5048` n `109` status `ready` deltaP `0.6276` edge `-0.0032` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5992` n `109` status `ready` deltaP `0.3282` edge `-0.0037` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.9071` n `109` status `ready` deltaP `-8.8076` edge `-0.0067` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1679` n `109` status `ready` deltaP `-1.8279` edge `-0.0118` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3101` n `109` status `ready` deltaP `2.9118` edge `-0.0013` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5926` n `109` status `ready` deltaP `-13.43` edge `-0.0109` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8059` n `109` status `ready` deltaP `-3.5296` edge `-0.0731` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.823` n `103` status `ready` deltaP `-2.4086` edge `-0.1178` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.3256` n `109` status `ready` deltaP `-5.9633` edge `-0.084` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5377` n `109` status `ready` deltaP `-15.6018` edge `-0.0781` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.7346` n `103` status `ready` deltaP `0.9624` edge `-0.0151` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8647` n `109` status `ready` deltaP `-19.0842` edge `-0.1714` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1865` n `109` status `ready` deltaP `-3.6656` edge `-0.2046` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6436` n `103` status `ready` deltaP `-21.698` edge `-0.0902` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.2182` n `109` status `ready` deltaP `0.7747` edge `-0.1815` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3862` n `103` status `ready` deltaP `-24.4421` edge `-1.3496` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5007` n `103` status `ready` deltaP `-33.5676` edge `-1.1165` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
