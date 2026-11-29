# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T09:22:29.086170+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8676`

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

- `market_context_high->equity_24h` score `2.8645` n `46` status `ready` deltaP `15.5948` edge `0.1538` maxDD `-0.1909`
- `market_context_high->metal_24h` score `1.3284` n `46` status `ready` deltaP `20.0257` edge `0.0002` maxDD `-0.1739`
- `market_context_high->fx_1h` score `0.6343` n `77` status `ready` deltaP `11.039` edge `0.0014` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1351` n `72` status `ready` deltaP `6.4871` edge `0.0076` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `0.1015` n `46` status `ready` deltaP `27.4909` edge `-0.0146` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.0585` n `77` status `ready` deltaP `3.6959` edge `0.0004` maxDD `-0.2694`
- `market_context_high->index_24h` score `-0.1334` n `46` status `ready` deltaP `5.3366` edge `0.006` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.1536` n `46` status `ready` deltaP `4.9442` edge `-0.0054` maxDD `-0.8958`
- `market_context_high->commodity_1h` score `-0.2467` n `77` status `ready` deltaP `-0.4997` edge `0.0063` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4875` n `72` status `ready` deltaP `3.4045` edge `0.0089` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.6388` n `77` status `ready` deltaP `-3.9953` edge `-0.0053` maxDD `-0.3299`
- `market_context_high->equity_1h` score `-0.7564` n `77` status `ready` deltaP `0.5036` edge `-0.0314` maxDD `-2.8474`
- `market_context_high->crypto_major_1h` score `-1.9846` n `77` status `ready` deltaP `-5.9939` edge `-0.048` maxDD `-10.651`
- `market_context_high->commodity_4h` score `-2.1434` n `72` status `ready` deltaP `-17.9539` edge `0.0027` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.612` n `72` status `ready` deltaP `-16.7852` edge `-0.1475` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1247` n `72` status `ready` deltaP `-22.1883` edge `-0.021` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.9075` n `77` status `ready` deltaP `-9.5945` edge `-0.1218` maxDD `-14.1889`
- `market_context_high->crypto_major_4h` score `-8.7215` n `72` status `ready` deltaP `-8.1132` edge `-0.2222` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.5171` n `72` status `ready` deltaP `-28.4722` edge `-0.5938` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-19.9133` n `46` status `ready` deltaP `-35.3034` edge `-0.6891` maxDD `-45.799`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
