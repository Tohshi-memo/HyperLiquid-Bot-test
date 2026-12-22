# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T01:07:30.617363+00:00`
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

- `market_context_high->metal_24h` score `-0.3438` n `103` status `ready` deltaP `4.8578` edge `0.0301` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.447` n `109` status `ready` deltaP `-1.806` edge `0.0012` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4754` n `109` status `ready` deltaP `7.9702` edge `0.0082` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5443` n `109` status `ready` deltaP `0.1785` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5922` n `109` status `ready` deltaP `0.4779` edge `-0.0038` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8962` n `109` status `ready` deltaP `-8.6579` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1844` n `109` status `ready` deltaP `-1.9803` edge `-0.0129` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3404` n `109` status `ready` deltaP `2.6069` edge `-0.0018` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5894` n `109` status `ready` deltaP `-13.43` edge `-0.0105` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7764` n `103` status `ready` deltaP `-1.8878` edge `-0.1153` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8153` n `109` status `ready` deltaP `-3.6793` edge `-0.0733` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3736` n `109` status `ready` deltaP `-6.2627` edge `-0.086` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4826` n `109` status `ready` deltaP `-15.3024` edge `-0.0755` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.8015` n `103` status `ready` deltaP `0.4416` edge `-0.0172` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.842` n `109` status `ready` deltaP `-18.9318` edge `-0.1695` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2062` n `109` status `ready` deltaP `-3.818` edge `-0.2061` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5767` n `103` status `ready` deltaP `-21.1772` edge `-0.0881` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1336` n `109` status `ready` deltaP `1.2321` edge `-0.1775` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.3306` n `103` status `ready` deltaP `-33.0468` edge `-1.1058` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4346` n `103` status `ready` deltaP `-24.4421` edge `-1.3558` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
