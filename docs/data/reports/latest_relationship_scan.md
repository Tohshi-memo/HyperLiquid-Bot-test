# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T21:52:28.241528+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11897`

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

- `news_risk_high->unknown_1h` score `19.9128` n `39` status `ready` deltaP `-4.514` edge `1.7171` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.4409` n `39` status `ready` deltaP `27.1733` edge `0.2469` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `2.9943` n `39` status `ready` deltaP `18.7735` edge `0.1968` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8765` n `39` status `ready` deltaP `26.8684` edge `0.0069` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.8053` n `39` status `ready` deltaP `22.4867` edge `0.0368` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8077` n `39` status `ready` deltaP `13.2236` edge `0.0005` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.54` n `39` status `ready` deltaP `10.3409` edge `0.0507` maxDD `-1.3663`
- `news_risk_high->fx_4h` score `0.4869` n `39` status `ready` deltaP `18.0387` edge `0.0001` maxDD `-0.3012`
- `news_risk_high->crypto_major_1h` score `0.4752` n `39` status `ready` deltaP `11.1086` edge `0.0497` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.3876` n `139` status `ready` deltaP `12.1043` edge `0.0594` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.3315` n `39` status `ready` deltaP `10.172` edge `0.0005` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3603` n `139` status `ready` deltaP `4.1109` edge `0.0051` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4522` n `139` status `ready` deltaP `2.0355` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5155` n `139` status `ready` deltaP `1.5573` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5353` n `139` status `ready` deltaP `9.4632` edge `-0.0008` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.6092` n `139` status `ready` deltaP `7.1107` edge `0.0266` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9409` n `139` status `ready` deltaP `-3.1706` edge `0.0082` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0465` n `139` status `ready` deltaP `-2.6139` edge `-0.0102` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0897` n `139` status `ready` deltaP `-1.9455` edge `0.0066` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4515` n `39` status `ready` deltaP `-9.1625` edge `-0.0057` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
