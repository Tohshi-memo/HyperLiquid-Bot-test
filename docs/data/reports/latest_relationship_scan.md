# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T21:52:33.089152+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11439`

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

- `risk_on_high->unknown_24h` score `814.5707` n `54` status `ready` deltaP `3.2986` edge `67.8589` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `814.5707` n `54` status `ready` deltaP `3.2986` edge `67.8589` maxDD `0.0`
- `market_context_high->unknown_24h` score `596.6915` n `224` status `ready` deltaP `3.2986` edge `49.7023` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.0689` n `54` status `ready` deltaP `3.2012` edge `19.4844` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.0689` n `54` status `ready` deltaP `3.2012` edge `19.4844` maxDD `0.0`
- `market_context_high->unknown_4h` score `183.806` n `224` status `ready` deltaP `0.0762` edge `15.3335` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `41.0044` n `54` status `ready` deltaP `-10.4347` edge `3.5136` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.0044` n `54` status `ready` deltaP `-10.4347` edge `3.5136` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.4543` n `224` status `ready` deltaP `-2.6305` edge `3.0824` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.5222` n `57` status `ready` deltaP `6.3294` edge `1.4231` maxDD `-0.0755`
- `macro_risk_high->crypto_alt_4h` score `14.6997` n `30` status `ready` deltaP `45.5996` edge `0.9271` maxDD `-0.1565`
- `macro_risk_high->crypto_major_4h` score `13.5938` n `30` status `ready` deltaP `48.9329` edge `0.8066` maxDD `0.0`
- `macro_risk_high->equity_4h` score `11.441` n `30` status `ready` deltaP `50.7622` edge `0.615` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6291` n `54` status `ready` deltaP `66.8402` edge `0.1201` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6291` n `54` status `ready` deltaP `66.8402` edge `0.1201` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `5.2337` n `57` status `ready` deltaP `17.354` edge `0.4514` maxDD `-6.143`
- `macro_risk_high->crypto_alt_1h` score `4.9941` n `33` status `ready` deltaP `23.0267` edge `0.295` maxDD `-1.5868`
- `macro_risk_high->index_4h` score `4.1885` n `30` status `ready` deltaP `46.9918` edge `0.0442` maxDD `-0.0082`
- `macro_risk_high->crypto_major_1h` score `4.1764` n `33` status `ready` deltaP `17.1158` edge `0.2678` maxDD `-1.7099`
- `macro_risk_high->metal_4h` score `2.9511` n `30` status `ready` deltaP `26.0569` edge `0.0852` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
