# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T00:07:27.310503+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9396`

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

- `market_context_high->commodity_24h` score `1.0557` n `61` status `ready` deltaP `19.5445` edge `0.0133` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.0657` n `100` status `ready` deltaP `11.0` edge `0.0192` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2748` n `103` status `ready` deltaP `0.7078` edge `0.006` maxDD `-0.3427`
- `market_context_high->fx_24h` score `-0.5868` n `61` status `ready` deltaP `6.6936` edge `-0.0212` maxDD `-1.1195`
- `market_context_high->metal_1h` score `-0.5879` n `103` status `ready` deltaP `0.186` edge `-0.0013` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6906` n `103` status `ready` deltaP `-1.606` edge `-0.0038` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8673` n `100` status `ready` deltaP `2.9695` edge `-0.0037` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5198` n `103` status `ready` deltaP `-10.4209` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.727` n `103` status `ready` deltaP `-3.3981` edge `-0.0689` maxDD `-6.388`
- `market_context_high->metal_24h` score `-2.0842` n `61` status `ready` deltaP `-14.1074` edge `0.0115` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-2.1039` n `100` status `ready` deltaP `-5.9817` edge `-0.0097` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.7891` n `103` status `ready` deltaP `-4.2963` edge `-0.0732` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.9948` n `61` status `ready` deltaP `-28.7055` edge `-0.0453` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.2447` n `103` status `ready` deltaP `-13.9367` edge `-0.0657` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4878` n `100` status `ready` deltaP `-17.4207` edge `-0.1263` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0525` n `100` status `ready` deltaP `-5.372` edge `-0.181` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9113` n `100` status `ready` deltaP `0.9512` edge `-0.1571` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-9.4185` n `61` status `ready` deltaP `-8.5796` edge `-0.7086` maxDD `-30.6695`
- `market_context_high->equity_24h` score `-13.2272` n `61` status `ready` deltaP `-42.8754` edge `-0.9551` maxDD `-20.3892`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
