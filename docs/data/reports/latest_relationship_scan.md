# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T04:52:37.082140+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8406`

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

- `market_context_high->metal_24h` score `0.0138` n `103` status `ready` deltaP `7.2883` edge `0.0437` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2423` n `109` status `ready` deltaP `10.1043` edge `0.0134` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4096` n `109` status `ready` deltaP `-1.2072` edge `0.002` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4652` n `109` status `ready` deltaP `1.0767` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5509` n `109` status `ready` deltaP `0.927` edge `-0.0015` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0467` n `109` status `ready` deltaP `-0.4559` edge `-0.0054` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4905` n `109` status `ready` deltaP `-11.7532` edge `-0.009` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8831` n `109` status `ready` deltaP `-4.2781` edge `-0.078` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8856` n `103` status `ready` deltaP `-3.1031` edge `-0.1212` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.4334` n `109` status `ready` deltaP `-15.003` edge `-0.0734` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.563` n `109` status `ready` deltaP `-7.1609` edge `-0.0958` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5889` n `103` status `ready` deltaP `2.0041` edge `-0.0099` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.6582` n `109` status `ready` deltaP `-17.4074` edge `-0.1561` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.3489` n `109` status `ready` deltaP `-4.7326` edge `-0.2183` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6489` n `103` status `ready` deltaP `-21.5244` edge `-0.0918` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.7604` n `109` status `ready` deltaP `-0.9021` edge `-0.2155` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.216` n `103` status `ready` deltaP `-23.7476` edge `-1.3324` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.4261` n `103` status `ready` deltaP `-33.2204` edge `-1.1126` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
