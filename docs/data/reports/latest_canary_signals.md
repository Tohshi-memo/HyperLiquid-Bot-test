# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T02:37:37.576443+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0365` n `13`; crypto_alt avg `0.1194` n `240`; crypto_major avg `0.1505` n `8`; equity avg `0.0319` n `169`; fx avg `0.0` n `6`; index avg `0.0014` n `27`; metal avg `0.0028` n `21`; unknown avg `0.2641` n `1278`
- 1h: commodity avg `-0.0008` n `13`; crypto_alt avg `0.2194` n `240`; crypto_major avg `0.3396` n `8`; equity avg `0.097` n `169`; fx avg `0.0058` n `6`; index avg `0.0024` n `27`; metal avg `0.0021` n `21`; unknown avg `-0.2127` n `1264`
- 4h: commodity avg `0.0296` n `13`; crypto_alt avg `0.5476` n `240`; crypto_major avg `0.0638` n `8`; equity avg `0.0036` n `169`; fx avg `0.0093` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0214` n `21`; unknown avg `1.5178` n `1242`
- 24h: commodity avg `0.0229` n `13`; crypto_alt avg `0.2796` n `240`; crypto_major avg `0.7761` n `8`; equity avg `0.2004` n `169`; fx avg `0.0341` n `6`; index avg `-0.0088` n `27`; metal avg `0.0099` n `21`; unknown avg `109.9486` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.158`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
