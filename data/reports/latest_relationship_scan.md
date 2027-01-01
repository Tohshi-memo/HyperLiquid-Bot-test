# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T03:37:26.966570+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11517`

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

- `risk_on_high->unknown_24h` score `469.3173` n `54` status `ready` deltaP `0.5208` edge `39.1063` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `469.3173` n `54` status `ready` deltaP `0.5208` edge `39.1063` maxDD `0.0`
- `news_risk_high->unknown_24h` score `451.2933` n `80` status `ready` deltaP `0.5208` edge `37.6043` maxDD `0.0`
- `market_context_high->unknown_24h` score `336.6681` n `235` status `ready` deltaP `0.5208` edge `28.0522` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5108` n `54` status `ready` deltaP `5.6402` edge `14.3383` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5108` n `54` status `ready` deltaP `5.6402` edge `14.3383` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1288` n `235` status `ready` deltaP `1.3849` edge `8.6021` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `69.3025` n `80` status `ready` deltaP `-8.3234` edge `5.8583` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6186` n `54` status `ready` deltaP `-6.8419` edge `2.4575` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6186` n `54` status `ready` deltaP `-6.8419` edge `2.4575` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8078` n `235` status `ready` deltaP `1.0383` edge `1.8374` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `16.9789` n `80` status `ready` deltaP `3.1402` edge `1.4104` maxDD `-0.6475`
- `risk_on_high->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3278` n `80` status `ready` deltaP `37.1875` edge `0.0705` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3018` n `54` status `ready` deltaP `19.6928` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3018` n `54` status `ready` deltaP `19.6928` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.852` n `80` status `ready` deltaP `17.9573` edge `-0.0045` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.7689` n `80` status `ready` deltaP `16.7515` edge `0.0105` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.6445` n `80` status `ready` deltaP `7.8518` edge `0.0964` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
