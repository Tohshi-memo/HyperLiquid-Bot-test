# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T09:37:25.648351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0219` n `13`; crypto_alt avg `0.0147` n `240`; crypto_major avg `0.0346` n `8`; equity avg `0.0532` n `169`; fx avg `0.0015` n `6`; index avg `0.0087` n `27`; metal avg `0.0068` n `21`; unknown avg `-0.1269` n `1277`
- 1h: commodity avg `-0.0313` n `13`; crypto_alt avg `0.006` n `240`; crypto_major avg `0.2085` n `8`; equity avg `0.1239` n `169`; fx avg `0.0013` n `6`; index avg `0.0178` n `27`; metal avg `0.0082` n `21`; unknown avg `0.5314` n `1263`
- 4h: commodity avg `-0.1377` n `13`; crypto_alt avg `-0.3719` n `240`; crypto_major avg `-0.069` n `8`; equity avg `0.0891` n `169`; fx avg `-0.0031` n `6`; index avg `0.0089` n `27`; metal avg `-0.0242` n `21`; unknown avg `0.202` n `1199`
- 24h: commodity avg `-0.8939` n `13`; crypto_alt avg `0.8986` n `240`; crypto_major avg `1.2584` n `8`; equity avg `1.8756` n `169`; fx avg `-0.1136` n `6`; index avg `0.2832` n `27`; metal avg `0.1485` n `21`; unknown avg `1.7374` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
