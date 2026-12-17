# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T22:37:25.776905+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `0.008` n `240`; crypto_major avg `0.1887` n `8`; equity avg `-0.0543` n `170`; fx avg `0.005` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0078` n `21`; unknown avg `0.1198` n `1279`
- 1h: commodity avg `0.0664` n `13`; crypto_alt avg `-0.3382` n `240`; crypto_major avg `-0.5589` n `8`; equity avg `-0.3864` n `170`; fx avg `0.0083` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0187` n `21`; unknown avg `0.5383` n `1255`
- 4h: commodity avg `0.1672` n `13`; crypto_alt avg `-0.4997` n `240`; crypto_major avg `-0.9613` n `8`; equity avg `-0.96` n `170`; fx avg `0.0353` n `6`; index avg `-0.05` n `27`; metal avg `-0.0749` n `21`; unknown avg `4.4725` n `1215`
- 24h: commodity avg `0.262` n `13`; crypto_alt avg `4.9867` n `240`; crypto_major avg `4.199` n `8`; equity avg `3.5667` n `170`; fx avg `-0.1282` n `6`; index avg `0.3849` n `27`; metal avg `0.6296` n `21`; unknown avg `287.4218` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1814`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1788`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
