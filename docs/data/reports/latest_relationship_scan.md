# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T01:07:23.453329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5916`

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

- `news_risk_high->crypto_major_24h` score `91.2349` n `53` status `ready` deltaP `59.9294` edge `7.4448` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2199` n `53` status `ready` deltaP `58.2911` edge `6.0102` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.7725` n `53` status `ready` deltaP `47.3725` edge `1.5991` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9341` n `53` status `ready` deltaP `35.4378` edge `1.1548` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.9054` n `53` status `ready` deltaP `32.9614` edge `0.852` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.8512` n `53` status `ready` deltaP `49.4719` edge `0.172` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.3926` n `53` status `ready` deltaP `29.103` edge `0.2224` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.6324` n `53` status `ready` deltaP `41.0033` edge `0.0536` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1027` n `53` status `ready` deltaP `35.8948` edge `0.0235` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0722` n `53` status `ready` deltaP `37.802` edge `0.0223` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9274` n `53` status `ready` deltaP `12.1427` edge `0.2914` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5252` n `53` status `ready` deltaP `6.1236` edge `0.1826` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1222` n `53` status `ready` deltaP `18.8219` edge `0.003` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1147` n `53` status `ready` deltaP `15.9163` edge `0.0137` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9471` n `53` status `ready` deltaP `4.6595` edge `0.1066` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2164` n `53` status `ready` deltaP `5.9739` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3306` n `53` status `ready` deltaP `0.6751` edge `-0.0008` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4894` n `53` status `ready` deltaP `-0.5536` edge `0.0206` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6477` n `53` status `ready` deltaP `-5.1661` edge `-0.0023` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0314` n `53` status `ready` deltaP `-1.7789` edge `0.0188` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
