# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T08:37:33.391776+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8920`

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

- `market_context_high->commodity_4h` score `0.0926` n `103` status `ready` deltaP `12.7457` edge `0.0237` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2078` n `103` status `ready` deltaP `1.7557` edge `0.0076` maxDD `-0.3427`
- `market_context_high->commodity_24h` score `-0.5287` n `95` status `ready` deltaP `9.0664` edge `-0.0476` maxDD `-1.45`
- `market_context_high->metal_1h` score `-0.6175` n `103` status `ready` deltaP `-0.1134` edge `-0.0031` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6499` n `103` status `ready` deltaP `-1.1569` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7343` n `103` status `ready` deltaP `5.0912` edge `-0.0008` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0273` n `95` status `ready` deltaP `0.3491` edge `0.0032` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4182` n `103` status `ready` deltaP `-6.0857` edge `-0.0155` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5249` n `103` status `ready` deltaP `-12.3683` edge `-0.0093` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5354` n `103` status `ready` deltaP `-10.5706` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6194` n `103` status `ready` deltaP `-2.4999` edge `-0.0611` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7255` n `103` status `ready` deltaP `-4.1466` edge `-0.0689` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4437` n `103` status `ready` deltaP `-15.284` edge `-0.0733` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.8063` n `103` status `ready` deltaP `-18.3859` edge `-0.1607` maxDD `-8.3768`
- `market_context_high->index_24h` score `-3.9556` n `95` status `ready` deltaP `-17.4639` edge `-0.0611` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.1306` n `103` status `ready` deltaP `-5.9496` edge `-0.1822` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.25` n `95` status `ready` deltaP `-8.0957` edge `-0.0429` maxDD `-4.5836`
- `market_context_high->crypto_major_4h` score `-6.1245` n `103` status `ready` deltaP `-0.4691` edge `-0.1654` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-19.3568` n `95` status `ready` deltaP `-22.5779` edge `-1.2395` maxDD `-71.3297`
- `market_context_high->equity_24h` score `-21.2201` n `95` status `ready` deltaP `-29.2737` edge `-1.0164` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
