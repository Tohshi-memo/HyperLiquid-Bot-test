# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T05:22:32.047396+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11068`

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

- `news_risk_high->unknown_24h` score `879.165` n `32` status `ready` deltaP `3.4722` edge `73.2406` maxDD `0.0`
- `risk_on_high->unknown_24h` score `696.7854` n `54` status `ready` deltaP `3.4722` edge `58.0423` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `696.7854` n `54` status `ready` deltaP `3.4722` edge `58.0423` maxDD `0.0`
- `market_context_high->unknown_24h` score `564.1362` n `235` status `ready` deltaP `3.4722` edge `46.9882` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.2954` n `54` status `ready` deltaP `4.878` edge `18.9921` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.2954` n `54` status `ready` deltaP `4.878` edge `18.9921` maxDD `0.0`
- `news_risk_high->unknown_4h` score `168.8126` n `39` status `ready` deltaP `4.878` edge `14.0352` maxDD `0.0`
- `market_context_high->unknown_4h` score `141.4745` n `245` status `ready` deltaP `0.7964` edge `11.8015` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `84.3824` n `39` status `ready` deltaP `-7.4697` edge `7.1032` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.9812` n `54` status `ready` deltaP `-8.0395` edge `3.9957` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.9812` n `54` status `ready` deltaP `-8.0395` edge `3.9957` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.8565` n `245` status `ready` deltaP `-0.1332` edge `2.9326` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.5556` n `32` status `ready` deltaP `54.3403` edge `1.8507` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.3502` n `32` status `ready` deltaP `21.7014` edge `1.2756` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.4459` n `32` status `ready` deltaP `49.8264` edge `0.5482` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8637` n `39` status `ready` deltaP `32.1764` edge `0.4668` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.8372` n `32` status `ready` deltaP `55.0347` edge `0.2862` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6784` n `39` status `ready` deltaP `17.2765` edge `0.4189` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
