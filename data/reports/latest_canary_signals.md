# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T17:13:28.800655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `0.0394` n `240`; crypto_major avg `0.1217` n `8`; equity avg `-0.0155` n `170`; fx avg `0.0021` n `6`; index avg `0.0006` n `27`; metal avg `-0.0011` n `21`; unknown avg `-0.1825` n `1243`
- 1h: commodity avg `0.0087` n `13`; crypto_alt avg `0.3367` n `240`; crypto_major avg `0.5974` n `8`; equity avg `0.1093` n `170`; fx avg `0.0001` n `6`; index avg `0.0035` n `27`; metal avg `0.0135` n `21`; unknown avg `-0.0691` n `1245`
- 4h: commodity avg `0.0216` n `13`; crypto_alt avg `-0.0041` n `240`; crypto_major avg `-0.1496` n `8`; equity avg `0.007` n `170`; fx avg `0.0147` n `6`; index avg `-0.0` n `27`; metal avg `0.0104` n `21`; unknown avg `0.0311` n `1237`
- 24h: commodity avg `0.0485` n `13`; crypto_alt avg `-1.2141` n `240`; crypto_major avg `-0.5211` n `8`; equity avg `-0.5195` n `170`; fx avg `-0.0038` n `6`; index avg `-0.0308` n `27`; metal avg `-0.0158` n `21`; unknown avg `-0.5213` n `976`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0482`, n `668`, weak_sample_signal
