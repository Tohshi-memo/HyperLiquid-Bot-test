# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T09:52:28.929341+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0007` n `13`; crypto_alt avg `-0.1091` n `240`; crypto_major avg `-0.1697` n `8`; equity avg `-0.032` n `170`; fx avg `-0.0125` n `6`; index avg `0.0015` n `27`; metal avg `0.0001` n `21`; unknown avg `0.1759` n `1283`
- 1h: commodity avg `0.0146` n `13`; crypto_alt avg `-0.1195` n `240`; crypto_major avg `0.0268` n `8`; equity avg `-0.0203` n `170`; fx avg `-0.0084` n `6`; index avg `-0.0011` n `27`; metal avg `0.0008` n `21`; unknown avg `1.4911` n `1273`
- 4h: commodity avg `0.015` n `13`; crypto_alt avg `0.1258` n `240`; crypto_major avg `0.5186` n `8`; equity avg `-0.0777` n `170`; fx avg `0.0016` n `6`; index avg `0.0017` n `27`; metal avg `0.0039` n `21`; unknown avg `1.2964` n `1194`
- 24h: commodity avg `0.0588` n `13`; crypto_alt avg `-1.2019` n `240`; crypto_major avg `-0.7722` n `8`; equity avg `-0.3902` n `170`; fx avg `-0.0052` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0465` n `21`; unknown avg `4.8723` n `954`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0592`, n `668`, weak_sample_signal
