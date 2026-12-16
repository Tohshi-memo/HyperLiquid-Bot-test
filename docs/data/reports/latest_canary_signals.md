# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T11:22:27.071599+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0589` n `13`; crypto_alt avg `0.0215` n `240`; crypto_major avg `0.2686` n `8`; equity avg `0.1214` n `169`; fx avg `-0.018` n `6`; index avg `0.0171` n `27`; metal avg `0.0311` n `21`; unknown avg `0.1177` n `1278`
- 1h: commodity avg `0.0934` n `13`; crypto_alt avg `-0.1043` n `240`; crypto_major avg `0.2749` n `8`; equity avg `-0.0145` n `169`; fx avg `-0.0553` n `6`; index avg `0.0058` n `27`; metal avg `0.0418` n `21`; unknown avg `3.9103` n `1266`
- 4h: commodity avg `0.0584` n `13`; crypto_alt avg `-0.1436` n `240`; crypto_major avg `-0.2953` n `8`; equity avg `-0.0269` n `169`; fx avg `-0.0192` n `6`; index avg `0.0304` n `27`; metal avg `-0.2676` n `21`; unknown avg `0.0381` n `1206`
- 24h: commodity avg `0.1731` n `13`; crypto_alt avg `0.3676` n `240`; crypto_major avg `-0.2521` n `8`; equity avg `0.7004` n `169`; fx avg `0.0817` n `6`; index avg `-0.0218` n `27`; metal avg `-0.3407` n `21`; unknown avg `43.9344` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1641`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1623`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1438`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
