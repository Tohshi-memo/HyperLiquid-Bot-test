# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T14:07:28.513659+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.9979` n `39` status `ready` deltaP `8.1614` edge `80.6193` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `650.2417` n `36` status `ready` deltaP `3.6458` edge `54.1625` maxDD `0.0`
- `news_risk_high->unknown_24h` score `352.4782` n `39` status `ready` deltaP `-4.0465` edge `29.4099` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `265.1581` n `36` status `ready` deltaP `5.9381` edge `22.0761` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.6211` n `39` status `ready` deltaP `9.7843` edge `4.1703` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2172` n `36` status `ready` deltaP `19.2708` edge `0.6223` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.083` n `36` status `ready` deltaP `11.4583` edge `0.372` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9758` n `36` status `ready` deltaP `29.8736` edge `0.0699` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8647` n `36` status `ready` deltaP `20.3125` edge `0.1885` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.745` n `36` status `ready` deltaP `30.2083` edge `0.0519` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.6956` n `36` status `ready` deltaP `22.7431` edge `0.1107` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.6395` n `36` status `ready` deltaP `14.7569` edge `0.0801` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3878` n `36` status `ready` deltaP `16.3673` edge `0.0283` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.3365` n `36` status `ready` deltaP `10.6538` edge `0.0725` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2318` n `39` status `ready` deltaP `18.8986` edge `0.0108` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8967` n `39` status `ready` deltaP `15.8771` edge `0.0035` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8751` n `39` status `ready` deltaP `21.8884` edge `-0.0075` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2826` n `39` status `ready` deltaP `8.9744` edge `0.0021` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2711` n `36` status `ready` deltaP `-9.3666` edge `0.1708` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0144` n `39` status `ready` deltaP `5.953` edge `-0.0047` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
