# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T04:22:25.581526+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0131` n `13`; crypto_alt avg `-0.0955` n `240`; crypto_major avg `0.0674` n `8`; equity avg `0.0226` n `169`; fx avg `-0.0075` n `6`; index avg `-0.01` n `27`; metal avg `0.0003` n `21`; unknown avg `-0.1127` n `1278`
- 1h: commodity avg `-0.0158` n `13`; crypto_alt avg `0.0409` n `240`; crypto_major avg `0.4174` n `8`; equity avg `0.3824` n `169`; fx avg `-0.039` n `6`; index avg `0.0051` n `27`; metal avg `0.0346` n `21`; unknown avg `-0.3475` n `1252`
- 4h: commodity avg `0.1946` n `13`; crypto_alt avg `1.7346` n `240`; crypto_major avg `1.4234` n `8`; equity avg `2.0904` n `169`; fx avg `-0.0396` n `6`; index avg `0.2907` n `27`; metal avg `0.0936` n `21`; unknown avg `5.3621` n `1246`
- 24h: commodity avg `0.0275` n `13`; crypto_alt avg `1.5493` n `240`; crypto_major avg `1.4153` n `8`; equity avg `0.8776` n `169`; fx avg `0.131` n `6`; index avg `0.0444` n `27`; metal avg `0.0673` n `21`; unknown avg `45.1247` n `1125`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1462`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
