# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T03:37:33.247381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `3.8966` n `58` status `ready` deltaP `0.4233` edge `0.3495` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.7505` n `46` status `ready` deltaP `23.4557` edge `0.2286` maxDD `-3.461`
- `news_risk_high->fx_1h` score `1.2085` n `58` status `ready` deltaP `18.5887` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->crypto_major_4h` score `1.0383` n `46` status `ready` deltaP `15.6018` edge `0.1283` maxDD `-7.6627`
- `news_risk_high->metal_4h` score `0.9258` n `46` status `ready` deltaP `16.364` edge `0.0006` maxDD `-0.27`
- `news_risk_high->fx_4h` score `0.7511` n `46` status `ready` deltaP `22.6537` edge `0.0032` maxDD `-0.3012`
- `news_risk_high->commodity_4h` score `0.7014` n `46` status `ready` deltaP `12.1222` edge `0.0193` maxDD `-0.6667`
- `news_risk_high->crypto_alt_1h` score `0.6814` n `58` status `ready` deltaP `8.1716` edge `0.0543` maxDD `-1.4929`
- `market_context_high->metal_24h` score `0.2991` n `139` status `ready` deltaP `11.2378` edge `0.0578` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.0929` n `58` status `ready` deltaP `5.7764` edge `-0.003` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.3245` n `139` status `ready` deltaP `4.7097` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4306` n `139` status `ready` deltaP `10.2303` edge `0.0287` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4444` n `139` status `ready` deltaP `2.1852` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5023` n `139` status `ready` deltaP `1.707` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.574` n `139` status `ready` deltaP `8.8535` edge `-0.0017` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.914` n `139` status `ready` deltaP `-2.7132` edge `0.0086` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9726` n `139` status `ready` deltaP `0.0362` edge `0.0084` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.02` n `139` status `ready` deltaP `-2.1648` edge `-0.0098` maxDD `-2.19`
- `news_risk_high->crypto_major_1h` score `-1.0251` n `58` status `ready` deltaP `-0.222` edge `-0.0333` maxDD `-5.0651`
- `news_risk_high->index_1h` score `-1.265` n `58` status `ready` deltaP `-11.2482` edge `-0.0029` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
