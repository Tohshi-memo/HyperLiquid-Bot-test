# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T11:07:26.597848+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.159` n `240`; crypto_major avg `-0.0612` n `8`; equity avg `-0.0422` n `170`; fx avg `0.0035` n `6`; index avg `-0.003` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.037` n `1273`
- 1h: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.2367` n `240`; crypto_major avg `-0.1306` n `8`; equity avg `-0.0203` n `170`; fx avg `0.009` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.857` n `1275`
- 4h: commodity avg `0.011` n `13`; crypto_alt avg `-0.3591` n `240`; crypto_major avg `0.1434` n `8`; equity avg `-0.2599` n `170`; fx avg `0.0056` n `6`; index avg `-0.0126` n `27`; metal avg `0.0103` n `21`; unknown avg `1.2508` n `1228`
- 24h: commodity avg `0.0203` n `13`; crypto_alt avg `-1.314` n `240`; crypto_major avg `-1.0251` n `8`; equity avg `-0.6019` n `170`; fx avg `-0.0031` n `6`; index avg `-0.0387` n `27`; metal avg `-0.0383` n `21`; unknown avg `0.3723` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
