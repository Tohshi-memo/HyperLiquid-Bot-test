# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T17:22:38.859323+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8365`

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

- `market_context_high->metal_24h` score `0.2316` n `103` status `ready` deltaP `8.33` edge `0.0549` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4393` n `114` status `ready` deltaP `1.497` edge `-0.003` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6618` n `114` status `ready` deltaP `-3.9999` edge `-0.0079` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8162` n `109` status `ready` deltaP `2.7453` edge `0.0028` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-1.0035` n `109` status `ready` deltaP `5.0739` edge `-0.0165` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0744` n `114` status `ready` deltaP `-0.8772` edge `-0.0056` maxDD `-0.9133`
- `market_context_high->fx_4h` score `-1.1689` n `109` status `ready` deltaP `4.4361` edge `0.0003` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.2896` n `114` status `ready` deltaP `-7.4456` edge `-0.0067` maxDD `-0.4235`
- `market_context_high->index_4h` score `-1.3602` n `109` status `ready` deltaP `-9.7715` edge `-0.0055` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2221` n `114` status `ready` deltaP `-5.6913` edge `-0.0858` maxDD `-8.8912`
- `market_context_high->commodity_24h` score `-2.4908` n `103` status `ready` deltaP `-6.4017` edge `-0.1768` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0179` n `109` status `ready` deltaP `-13.7489` edge `-0.0984` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6396` n `103` status `ready` deltaP `1.3096` edge `-0.0095` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-3.728` n `114` status `ready` deltaP `-14.1191` edge `-0.0762` maxDD `-5.894`
- `market_context_high->crypto_alt_4h` score `-3.8889` n `109` status `ready` deltaP `-2.1412` edge `-0.1766` maxDD `-18.6158`
- `market_context_high->crypto_major_1h` score `-4.1352` n `114` status `ready` deltaP `-8.6432` edge `-0.0953` maxDD `-9.3344`
- `market_context_high->index_24h` score `-4.3556` n `103` status `ready` deltaP `-20.4828` edge `-0.0743` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8223` n `109` status `ready` deltaP `1.6894` edge `-0.1546` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.4258` n `103` status `ready` deltaP `-24.8871` edge `-0.8348` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.4715` n `103` status `ready` deltaP `-20.2754` edge `-1.2601` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
