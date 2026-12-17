# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T14:52:48.854211+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0354` n `13`; crypto_alt avg `0.255` n `240`; crypto_major avg `0.3706` n `8`; equity avg `0.427` n `170`; fx avg `-0.0127` n `6`; index avg `0.0654` n `27`; metal avg `0.0005` n `21`; unknown avg `0.3631` n `1278`
- 1h: commodity avg `-0.1086` n `13`; crypto_alt avg `0.1701` n `240`; crypto_major avg `0.2522` n `8`; equity avg `1.4142` n `170`; fx avg `-0.0486` n `6`; index avg `0.1584` n `27`; metal avg `0.0286` n `21`; unknown avg `0.1311` n `1260`
- 4h: commodity avg `-0.1457` n `13`; crypto_alt avg `0.5016` n `240`; crypto_major avg `0.3818` n `8`; equity avg `1.0344` n `170`; fx avg `-0.1429` n `6`; index avg `0.0789` n `27`; metal avg `0.1211` n `21`; unknown avg `-0.1088` n `1246`
- 24h: commodity avg `0.4542` n `13`; crypto_alt avg `4.3053` n `240`; crypto_major avg `5.0037` n `8`; equity avg `5.6036` n `170`; fx avg `-0.2223` n `6`; index avg `0.531` n `27`; metal avg `0.7558` n `21`; unknown avg `5.1093` n `1100`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
