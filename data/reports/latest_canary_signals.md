# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T04:22:41.516133+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `-0.0907` n `240`; crypto_major avg `0.0462` n `8`; equity avg `0.0417` n `170`; fx avg `-0.0098` n `6`; index avg `0.0021` n `27`; metal avg `-0.0019` n `21`; unknown avg `0.5287` n `1290`
- 1h: commodity avg `0.0071` n `13`; crypto_alt avg `0.4429` n `240`; crypto_major avg `0.397` n `8`; equity avg `0.049` n `170`; fx avg `-0.0274` n `6`; index avg `0.0008` n `27`; metal avg `-0.0024` n `21`; unknown avg `-0.0041` n `1256`
- 4h: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.7596` n `240`; crypto_major avg `-0.7877` n `8`; equity avg `-0.2311` n `170`; fx avg `-0.0308` n `6`; index avg `-0.0235` n `27`; metal avg `-0.0411` n `21`; unknown avg `1.3959` n `1254`
- 24h: commodity avg `-0.0053` n `13`; crypto_alt avg `-0.4974` n `240`; crypto_major avg `-0.6294` n `8`; equity avg `-0.3117` n `170`; fx avg `-0.0314` n `6`; index avg `-0.0285` n `27`; metal avg `-0.0512` n `21`; unknown avg `5.2953` n `930`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
