# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T05:07:43.168903+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `0.0841` n `240`; crypto_major avg `-0.0217` n `8`; equity avg `0.0134` n `170`; fx avg `-0.0104` n `6`; index avg `0.0` n `27`; metal avg `0.0004` n `21`; unknown avg `0.0575` n `1270`
- 1h: commodity avg `0.0005` n `13`; crypto_alt avg `-0.0499` n `240`; crypto_major avg `0.0394` n `8`; equity avg `0.0532` n `170`; fx avg `-0.0218` n `6`; index avg `0.0071` n `27`; metal avg `0.0029` n `21`; unknown avg `0.2883` n `1270`
- 4h: commodity avg `-0.0174` n `13`; crypto_alt avg `-0.7997` n `240`; crypto_major avg `-1.0106` n `8`; equity avg `-0.2097` n `170`; fx avg `-0.0425` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0335` n `21`; unknown avg `1.0127` n `1252`
- 24h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.6319` n `240`; crypto_major avg `-0.5002` n `8`; equity avg `-0.3302` n `170`; fx avg `-0.0433` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0402` n `21`; unknown avg `5.2467` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
