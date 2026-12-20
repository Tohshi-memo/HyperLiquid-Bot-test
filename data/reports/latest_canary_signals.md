# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T09:37:51.092067+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0135` n `13`; crypto_alt avg `0.0541` n `240`; crypto_major avg `0.277` n `8`; equity avg `0.0338` n `170`; fx avg `-0.0004` n `6`; index avg `-0.0011` n `27`; metal avg `0.0017` n `21`; unknown avg `0.7003` n `1283`
- 1h: commodity avg `0.0198` n `13`; crypto_alt avg `-0.1775` n `240`; crypto_major avg `0.1038` n `8`; equity avg `-0.0155` n `170`; fx avg `0.0048` n `6`; index avg `-0.0062` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.0354` n `1267`
- 4h: commodity avg `0.0169` n `13`; crypto_alt avg `0.4066` n `240`; crypto_major avg `0.8348` n `8`; equity avg `-0.0127` n `170`; fx avg `0.0143` n `6`; index avg `0.0006` n `27`; metal avg `0.0084` n `21`; unknown avg `-0.1365` n `1194`
- 24h: commodity avg `0.062` n `13`; crypto_alt avg `-1.0982` n `240`; crypto_major avg `-0.5147` n `8`; equity avg `-0.3979` n `170`; fx avg `-0.001` n `6`; index avg `-0.0289` n `27`; metal avg `-0.0516` n `21`; unknown avg `4.9108` n `958`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
