# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T10:52:29.582006+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11104`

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

- `risk_on_high->unknown_24h` score `767.8818` n `54` status `ready` deltaP `3.4722` edge `63.967` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `767.8818` n `54` status `ready` deltaP `3.4722` edge `63.967` maxDD `0.0`
- `market_context_high->unknown_24h` score `604.0578` n `241` status `ready` deltaP `3.4722` edge `50.315` maxDD `0.0`
- `risk_on_high->unknown_4h` score `239.0095` n `54` status `ready` deltaP `4.2683` edge `19.889` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `239.0095` n `54` status `ready` deltaP `4.2683` edge `19.889` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.1886` n `245` status `ready` deltaP `0.1867` edge `12.6984` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `71.1271` n `30` status `ready` deltaP `4.2683` edge `5.8988` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.6086` n `54` status `ready` deltaP `-9.0874` edge `4.1383` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.6086` n `54` status `ready` deltaP `-9.0874` edge `4.1383` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.4839` n `245` status `ready` deltaP `-1.1811` edge `3.0752` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `16.4984` n `37` status `ready` deltaP `-1.3797` edge `1.4056` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `8.6253` n `30` status `ready` deltaP `27.7338` edge `0.5663` maxDD `-1.26`
- `news_risk_high->crypto_major_4h` score `6.8289` n `30` status `ready` deltaP `23.4857` edge `0.4385` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `2.3894` n `37` status `ready` deltaP `10.6571` edge `0.1835` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4479` n `54` status `ready` deltaP `21.3697` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4479` n `54` status `ready` deltaP `21.3697` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.2046` n `37` status `ready` deltaP `4.8026` edge `0.1807` maxDD `-1.9957`
- `news_risk_high->metal_4h` score `1.0564` n `30` status `ready` deltaP `23.0284` edge `0.0053` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
