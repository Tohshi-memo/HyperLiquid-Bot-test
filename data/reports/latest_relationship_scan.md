# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T03:52:26.355016+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8550`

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

- `market_context_high->metal_24h` score `-0.0897` n `103` status `ready` deltaP `6.5939` edge `0.0397` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3078` n `109` status `ready` deltaP `9.4946` edge `0.012` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4384` n `109` status `ready` deltaP `-1.6563` edge `0.0013` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4904` n `109` status `ready` deltaP `0.7773` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5735` n `109` status `ready` deltaP `0.6276` edge `-0.0024` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0979` n `109` status `ready` deltaP `-1.0657` edge `-0.0079` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2981` n `109` status `ready` deltaP `2.9118` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5293` n `109` status `ready` deltaP `-12.363` edge `-0.0099` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8628` n `109` status `ready` deltaP `-3.9787` edge `-0.0774` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.881` n `103` status `ready` deltaP `-3.1031` edge `-0.1206` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.455` n `109` status `ready` deltaP `-15.003` edge `-0.0752` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4983` n `109` status `ready` deltaP `-6.8615` edge `-0.0924` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6009` n `103` status `ready` deltaP `2.0041` edge `-0.0109` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.7453` n `109` status `ready` deltaP `-18.0171` edge `-0.1632` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2509` n `109` status `ready` deltaP `-4.1229` edge `-0.2098` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6863` n `103` status `ready` deltaP `-21.8716` edge `-0.0926` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.5496` n `109` status `ready` deltaP `-0.2923` edge `-0.202` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3199` n `103` status `ready` deltaP `-24.4421` edge `-1.3411` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.6105` n `103` status `ready` deltaP `-33.7413` edge `-1.1245` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
