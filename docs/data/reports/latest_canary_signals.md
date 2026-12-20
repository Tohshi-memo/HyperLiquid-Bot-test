# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T13:22:52.406977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.027` n `13`; crypto_alt avg `1.0179` n `240`; crypto_major avg `1.0773` n `8`; equity avg `0.1821` n `170`; fx avg `-0.0008` n `6`; index avg `0.0105` n `27`; metal avg `0.0161` n `21`; unknown avg `1.99` n `1291`
- 1h: commodity avg `0.0268` n `13`; crypto_alt avg `0.9004` n `240`; crypto_major avg `1.1618` n `8`; equity avg `0.1961` n `170`; fx avg `0.0012` n `6`; index avg `0.0122` n `27`; metal avg `0.0178` n `21`; unknown avg `1.2141` n `1271`
- 4h: commodity avg `0.0401` n `13`; crypto_alt avg `0.3811` n `240`; crypto_major avg `1.3626` n `8`; equity avg `0.0389` n `170`; fx avg `-0.0011` n `6`; index avg `-0.0026` n `27`; metal avg `0.0222` n `21`; unknown avg `1.0499` n `1259`
- 24h: commodity avg `0.0612` n `13`; crypto_alt avg `-0.3761` n `240`; crypto_major avg `0.604` n `8`; equity avg `-0.3791` n `170`; fx avg `0.0015` n `6`; index avg `-0.0364` n `27`; metal avg `0.0006` n `21`; unknown avg `-0.3466` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
