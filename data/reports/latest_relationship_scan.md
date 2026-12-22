# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T04:22:39.989808+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8502`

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

- `market_context_high->metal_24h` score `-0.0427` n `103` status `ready` deltaP `6.9411` edge `0.0413` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2751` n `109` status `ready` deltaP `9.7995` edge `0.0127` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.422` n `109` status `ready` deltaP `-1.3569` edge `0.0014` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4904` n `109` status `ready` deltaP `0.7773` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5711` n `109` status `ready` deltaP `0.6276` edge `-0.0021` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0734` n `109` status `ready` deltaP `-0.7608` edge `-0.0068` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5103` n `109` status `ready` deltaP `-12.0581` edge `-0.0095` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.8841` n `103` status `ready` deltaP `-3.1031` edge `-0.121` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8885` n `109` status `ready` deltaP `-4.2781` edge `-0.0787` maxDD `-6.792`
- `market_context_high->equity_1h` score `-3.4466` n `109` status `ready` deltaP `-15.003` edge `-0.0745` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5558` n `109` status `ready` deltaP `-7.1609` edge `-0.0952` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5949` n `103` status `ready` deltaP `2.0041` edge `-0.0104` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.7052` n `109` status `ready` deltaP `-17.7123` edge `-0.1601` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.3026` n `109` status `ready` deltaP `-4.4277` edge `-0.2144` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6839` n `103` status `ready` deltaP `-21.8716` edge `-0.0924` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.6676` n `109` status `ready` deltaP `-0.5972` edge `-0.2098` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.2808` n `103` status `ready` deltaP `-24.0948` edge `-1.3384` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5439` n `103` status `ready` deltaP `-33.5676` edge `-1.1201` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
