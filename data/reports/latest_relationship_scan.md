# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T04:07:37.193246+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8526`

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

- `market_context_high->metal_24h` score `-0.0662` n `103` status `ready` deltaP `6.7675` edge `0.0405` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2909` n `109` status `ready` deltaP `9.647` edge `0.0124` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4298` n `109` status `ready` deltaP `-1.5066` edge `0.0014` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4904` n `109` status `ready` deltaP `0.7773` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5727` n `109` status `ready` deltaP `0.6276` edge `-0.0023` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0853` n `109` status `ready` deltaP `-0.9133` edge `-0.0073` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2981` n `109` status `ready` deltaP `2.9118` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5198` n `109` status `ready` deltaP `-12.2105` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8776` n `109` status `ready` deltaP `-4.1284` edge `-0.0783` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8825` n `103` status `ready` deltaP `-3.1031` edge `-0.1208` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.4514` n `109` status `ready` deltaP `-15.003` edge `-0.0749` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5306` n `109` status `ready` deltaP `-7.0112` edge `-0.0941` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5985` n `103` status `ready` deltaP `2.0041` edge `-0.0107` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.7257` n `109` status `ready` deltaP `-17.8647` edge `-0.1617` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.276` n `109` status `ready` deltaP `-4.2753` edge `-0.212` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6851` n `103` status `ready` deltaP `-21.8716` edge `-0.0925` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.6086` n `109` status `ready` deltaP `-0.4448` edge `-0.2059` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3023` n `103` status `ready` deltaP `-24.2684` edge `-1.34` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5889` n `103` status `ready` deltaP `-33.7413` edge `-1.1227` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
