# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T08:52:46.735968+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5579`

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

- `news_risk_high->unknown_4h` score `964.725` n `39` status `ready` deltaP `5.8748` edge `80.3618` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `522.3529` n `31` status `ready` deltaP `3.6458` edge `43.5051` maxDD `0.0`
- `news_risk_high->unknown_24h` score `473.3938` n `39` status `ready` deltaP `-4.0465` edge `39.4862` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `255.9615` n `36` status `ready` deltaP `4.5908` edge `21.3187` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.4245` n `39` status `ready` deltaP `8.437` edge `3.4129` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5055` n `31` status `ready` deltaP `19.5788` edge `0.7276` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.2435` n `31` status `ready` deltaP `17.6691` edge `0.5641` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1407` n `31` status `ready` deltaP `35.4615` edge `0.2018` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.0065` n `31` status `ready` deltaP `24.048` edge `0.132` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.8427` n `36` status `ready` deltaP `29.1251` edge `0.0638` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.745` n `31` status `ready` deltaP `18.246` edge `0.1923` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3944` n `31` status `ready` deltaP `27.5202` edge `0.0406` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.4777` n `36` status `ready` deltaP `16.9661` edge `0.0318` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4635` n `36` status `ready` deltaP `11.416` edge `0.078` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2108` n `39` status `ready` deltaP `18.4412` edge `0.0121` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1327` n `39` status `ready` deltaP `18.3162` edge `0.0069` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9917` n `39` status `ready` deltaP `22.062` edge `0.0063` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.3691` n `36` status `ready` deltaP `-8.7568` edge `0.1793` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2795` n `39` status `ready` deltaP `8.9744` edge `0.0017` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.0969` n `39` status `ready` deltaP `6.7152` edge `0.0008` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
