# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T21:07:30.287020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0114` n `13`; crypto_alt avg `-0.0859` n `240`; crypto_major avg `-0.054` n `8`; equity avg `-0.0774` n `170`; fx avg `-0.0026` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.7158` n `1137`
- 1h: commodity avg `0.0017` n `13`; crypto_alt avg `-0.5154` n `240`; crypto_major avg `-0.3817` n `8`; equity avg `-0.1276` n `170`; fx avg `-0.0138` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0099` n `21`; unknown avg `0.2737` n `1135`
- 4h: commodity avg `-0.0432` n `13`; crypto_alt avg `-0.1957` n `240`; crypto_major avg `0.1116` n `8`; equity avg `0.1149` n `170`; fx avg `-0.0035` n `6`; index avg `0.0176` n `27`; metal avg `0.0072` n `21`; unknown avg `0.1161` n `1115`
- 24h: commodity avg `0.0036` n `13`; crypto_alt avg `-1.1509` n `240`; crypto_major avg `-0.3029` n `8`; equity avg `-0.3482` n `170`; fx avg `-0.0092` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0103` n `21`; unknown avg `-0.1591` n `1034`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
