# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T09:37:46.222893+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10698`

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

- `news_risk_high->unknown_24h` score `541.921` n `57` status `ready` deltaP `0.8681` edge `45.1543` maxDD `0.0`
- `risk_on_high->unknown_24h` score `521.0662` n `54` status `ready` deltaP `0.8681` edge `43.4164` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `521.0662` n `54` status `ready` deltaP `0.8681` edge `43.4164` maxDD `0.0`
- `market_context_high->unknown_24h` score `388.417` n `235` status `ready` deltaP `0.8681` edge `32.3623` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.5544` n `54` status `ready` deltaP `5.6402` edge `14.0086` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.5544` n `54` status `ready` deltaP `5.6402` edge `14.0086` maxDD `0.0`
- `news_risk_high->unknown_4h` score `107.3172` n `57` status `ready` deltaP `5.6402` edge `8.9055` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.1724` n `235` status `ready` deltaP `1.3849` edge `8.2724` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.3203` n `57` status `ready` deltaP `-7.7713` edge `4.5167` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0683` n `54` status `ready` deltaP `-6.9916` edge `3.0793` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0683` n `54` status `ready` deltaP `-6.9916` edge `3.0793` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.2575` n `235` status `ready` deltaP `0.8886` edge `2.4592` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `7.0522` n `57` status `ready` deltaP `39.2818` edge `0.3507` maxDD `-0.6585`
- `risk_on_high->fx_24h` score `6.1773` n `54` status `ready` deltaP `62.1527` edge `0.1137` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1773` n `54` status `ready` deltaP `62.1527` edge `0.1137` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6868` n `57` status `ready` deltaP `34.3841` edge `0.1191` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3505` n `54` status `ready` deltaP `20.3026` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3505` n `54` status `ready` deltaP `20.3026` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8113` n `57` status `ready` deltaP `11.9603` edge `0.0049` maxDD `-0.0289`
- `news_risk_high->metal_1h` score `0.7879` n `57` status `ready` deltaP `16.517` edge `0.0145` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
