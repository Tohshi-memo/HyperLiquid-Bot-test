# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T13:37:26.152381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.0452` n `53` status `ready` deltaP `60.6227` edge `7.5077` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.8032` n `53` status `ready` deltaP `50.4921` edge `5.8608` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.8288` n `53` status `ready` deltaP `43.9063` edge `1.3769` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7059` n `53` status `ready` deltaP `34.3707` edge `1.1429` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2685` n `53` status `ready` deltaP `30.3699` edge `0.8162` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.1451` n `53` status `ready` deltaP `37.7685` edge `0.394` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9299` n `53` status `ready` deltaP `49.9918` edge `0.1751` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.8922` n `53` status `ready` deltaP `41.4606` edge `0.0722` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1772` n `53` status `ready` deltaP `36.2414` edge `0.0274` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0004` n `53` status `ready` deltaP `37.0398` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9442` n `53` status `ready` deltaP `11.8433` edge `0.2948` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4282` n `53` status `ready` deltaP `5.3751` edge `0.1795` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3429` n `53` status `ready` deltaP `20.6512` edge `0.0092` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2418` n `53` status `ready` deltaP `16.9642` edge `0.0173` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.8607` n `53` status `ready` deltaP `4.6595` edge `0.0994` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1445` n `53` status `ready` deltaP `5.0757` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1329` n `53` status `ready` deltaP `2.6212` edge `0.0027` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5541` n `53` status `ready` deltaP `-1.1524` edge `0.0192` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6851` n `53` status `ready` deltaP `-5.7649` edge `-0.0031` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1155` n `53` status `ready` deltaP `-2.6455` edge `0.0138` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
