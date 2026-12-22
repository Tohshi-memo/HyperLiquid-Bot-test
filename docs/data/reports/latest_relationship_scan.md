# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T02:37:42.554424+00:00`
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

- `market_context_high->metal_24h` score `-0.1849` n `103` status `ready` deltaP `5.8994` edge `0.0364` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3928` n `109` status `ready` deltaP `8.7324` edge `0.01` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.429` n `109` status `ready` deltaP `-1.5066` edge `0.0015` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5179` n `109` status `ready` deltaP `0.4779` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6171` n `109` status `ready` deltaP `0.0288` edge `-0.004` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.9079` n `109` status `ready` deltaP `-8.8076` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1578` n `109` status `ready` deltaP `-1.8279` edge `-0.0105` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3053` n `109` status `ready` deltaP `2.9118` edge `-0.0009` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5759` n `109` status `ready` deltaP `-13.1252` edge `-0.0108` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8394` n `109` status `ready` deltaP `-3.829` edge `-0.0754` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8489` n `103` status `ready` deltaP `-2.7559` edge `-0.1188` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.364` n `109` status `ready` deltaP `-6.113` edge `-0.0862` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5401` n `109` status `ready` deltaP `-15.6018` edge `-0.0783` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.6738` n `103` status `ready` deltaP `1.4832` edge `-0.0135` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8356` n `109` status `ready` deltaP `-18.7793` edge `-0.1697` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1724` n `109` status `ready` deltaP `-3.5131` edge `-0.2038` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6755` n `103` status `ready` deltaP `-21.8716` edge `-0.0917` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.2966` n `109` status `ready` deltaP `0.4699` edge `-0.186` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3441` n `103` status `ready` deltaP `-24.4421` edge `-1.3442` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5889` n `103` status `ready` deltaP `-33.7413` edge `-1.1227` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
