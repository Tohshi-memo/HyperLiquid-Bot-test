# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T21:22:30.483780+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.45` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0246` n `13`; crypto_alt avg `-0.0245` n `240`; crypto_major avg `0.0299` n `8`; equity avg `-0.0085` n `169`; fx avg `-0.0036` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0098` n `21`; unknown avg `0.127` n `1272`
- 1h: commodity avg `0.0422` n `13`; crypto_alt avg `-0.1454` n `240`; crypto_major avg `-0.3247` n `8`; equity avg `-0.1313` n `169`; fx avg `-0.0105` n `6`; index avg `-0.0201` n `27`; metal avg `-0.0461` n `21`; unknown avg `3.1618` n `1219`
- 4h: commodity avg `0.069` n `13`; crypto_alt avg `0.594` n `240`; crypto_major avg `1.3969` n `8`; equity avg `0.7631` n `169`; fx avg `0.0028` n `6`; index avg `0.0731` n `27`; metal avg `-0.0482` n `21`; unknown avg `3.4973` n `1204`
- 24h: commodity avg `0.2494` n `13`; crypto_alt avg `0.5585` n `240`; crypto_major avg `0.3534` n `8`; equity avg `0.8659` n `169`; fx avg `0.1319` n `6`; index avg `0.1578` n `27`; metal avg `-0.2484` n `21`; unknown avg `22.5221` n `1138`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1399`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.137`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
