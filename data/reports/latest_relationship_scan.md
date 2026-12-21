# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T22:37:31.187098+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8910`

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

- `market_context_high->commodity_4h` score `-0.4035` n `107` status `ready` deltaP `8.6734` edge `0.0095` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4446` n `109` status `ready` deltaP `-1.806` edge `0.0015` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5096` n `109` status `ready` deltaP `0.6276` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5797` n `109` status `ready` deltaP `0.7773` edge `-0.0042` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.6211` n `103` status `ready` deltaP `3.2071` edge `0.018` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.8707` n `107` status `ready` deltaP `2.8736` edge `-0.0035` maxDD `-0.516`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.2529` n `107` status `ready` deltaP `-2.9063` edge `-0.0155` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5789` n `107` status `ready` deltaP `-13.3919` edge `-0.0094` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.6071` n `103` status `ready` deltaP `-0.2221` edge `-0.1047` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.7677` n `109` status `ready` deltaP `-3.5296` edge `-0.0682` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.2776` n `109` status `ready` deltaP `-6.113` edge `-0.079` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4862` n `109` status `ready` deltaP `-15.3024` edge `-0.0758` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8282` n `107` status `ready` deltaP `-19.1318` edge `-0.1664` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9982` n `103` status `ready` deltaP `-1.2368` edge `-0.0224` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1312` n `107` status `ready` deltaP `-3.5759` edge `-0.1981` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3716` n `103` status `ready` deltaP `-19.4983` edge `-0.0822` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0185` n `107` status `ready` deltaP `1.4417` edge `-0.1693` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.9168` n `103` status `ready` deltaP `-31.354` edge `-1.0826` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.6082` n `103` status `ready` deltaP `-24.7059` edge `-1.3763` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
