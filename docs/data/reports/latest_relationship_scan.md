# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T02:07:24.862919+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11067`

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

- `news_risk_high->unknown_24h` score `795.2149` n `38` status `ready` deltaP `3.6458` edge `66.2436` maxDD `0.0`
- `risk_on_high->unknown_24h` score `672.7441` n `54` status `ready` deltaP `3.6458` edge `56.0377` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `672.7441` n `54` status `ready` deltaP `3.6458` edge `56.0377` maxDD `0.0`
- `market_context_high->unknown_24h` score `540.0949` n `235` status `ready` deltaP `3.6458` edge `44.9836` maxDD `0.0`
- `risk_on_high->unknown_4h` score `231.2376` n `54` status `ready` deltaP `5.6402` edge `19.2322` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `231.2376` n `54` status `ready` deltaP `5.6402` edge `19.2322` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.4167` n `245` status `ready` deltaP `1.5586` edge `12.0416` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `114.5136` n `45` status `ready` deltaP `5.6402` edge `9.5052` maxDD `0.0`
- `news_risk_high->unknown_1h` score `68.7482` n `45` status `ready` deltaP `-4.9269` edge `5.7834` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.73` n `54` status `ready` deltaP `-7.8898` edge `4.0571` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.73` n `54` status `ready` deltaP `-7.8898` edge `4.0571` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.6053` n `245` status `ready` deltaP `0.0165` edge `2.994` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `11.3172` n `38` status `ready` deltaP `38.2036` edge `1.3285` maxDD `-8.5809`
- `news_risk_high->equity_24h` score `9.6255` n `38` status `ready` deltaP `48.5562` edge `0.4883` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `6.9414` n `38` status `ready` deltaP `52.7778` edge `0.2266` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `4.9383` n `38` status `ready` deltaP `9.8593` edge `0.7765` maxDD `-12.0623`
- `news_risk_high->metal_4h` score `1.6279` n `45` status `ready` deltaP `24.8815` edge `0.0015` maxDD `-0.5375`
- `news_risk_high->crypto_major_4h` score `1.6045` n `45` status `ready` deltaP `21.0467` edge `0.2109` maxDD `-9.641`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
