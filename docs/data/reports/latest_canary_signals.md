# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T11:52:30.890100+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `-0.0871` n `240`; crypto_major avg `0.028` n `8`; equity avg `-0.0077` n `170`; fx avg `0.0022` n `6`; index avg `0.0008` n `27`; metal avg `0.0016` n `21`; unknown avg `0.3486` n `1291`
- 1h: commodity avg `0.0158` n `13`; crypto_alt avg `-0.1382` n `240`; crypto_major avg `0.2163` n `8`; equity avg `0.0113` n `170`; fx avg `0.007` n `6`; index avg `-0.0001` n `27`; metal avg `0.0039` n `21`; unknown avg `-0.1232` n `1273`
- 4h: commodity avg `0.0191` n `13`; crypto_alt avg `-0.6122` n `240`; crypto_major avg `0.1311` n `8`; equity avg `-0.2585` n `170`; fx avg `0.0031` n `6`; index avg `-0.0121` n `27`; metal avg `0.0038` n `21`; unknown avg `0.4469` n `1228`
- 24h: commodity avg `0.0408` n `13`; crypto_alt avg `-1.3353` n `240`; crypto_major avg `-0.8395` n `8`; equity avg `-0.522` n `170`; fx avg `-0.0006` n `6`; index avg `-0.0307` n `27`; metal avg `-0.0373` n `21`; unknown avg `-0.4146` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
