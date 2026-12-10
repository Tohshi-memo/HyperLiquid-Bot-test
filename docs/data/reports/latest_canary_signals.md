# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T16:07:41.610553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0848` n `13`; crypto_alt avg `-0.1806` n `240`; crypto_major avg `-0.1589` n `8`; equity avg `-0.631` n `169`; fx avg `0.0168` n `6`; index avg `-0.059` n `27`; metal avg `0.0358` n `21`; unknown avg `1.3011` n `1244`
- 1h: commodity avg `-0.248` n `13`; crypto_alt avg `0.1922` n `240`; crypto_major avg `0.0537` n `8`; equity avg `-1.2199` n `169`; fx avg `-0.0079` n `6`; index avg `-0.1607` n `27`; metal avg `-0.0767` n `21`; unknown avg `0.9463` n `1244`
- 4h: commodity avg `0.1573` n `13`; crypto_alt avg `-0.7415` n `240`; crypto_major avg `-1.0942` n `8`; equity avg `-1.2492` n `169`; fx avg `-0.074` n `6`; index avg `-0.1761` n `27`; metal avg `-0.3506` n `21`; unknown avg `0.146` n `1250`
- 24h: commodity avg `0.0364` n `13`; crypto_alt avg `-1.5594` n `240`; crypto_major avg `-3.8227` n `8`; equity avg `-2.2119` n `169`; fx avg `-0.1104` n `6`; index avg `-0.2897` n `27`; metal avg `-0.5309` n `21`; unknown avg `77.0604` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
