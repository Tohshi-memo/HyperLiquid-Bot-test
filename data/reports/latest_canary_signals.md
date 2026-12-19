# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T05:37:38.823016+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `-0.1013` n `240`; crypto_major avg `0.094` n `8`; equity avg `-0.0187` n `170`; fx avg `-0.0008` n `6`; index avg `0.0002` n `27`; metal avg `0.0044` n `21`; unknown avg `0.6677` n `1282`
- 1h: commodity avg `0.0015` n `13`; crypto_alt avg `0.1127` n `240`; crypto_major avg `0.0784` n `8`; equity avg `0.0168` n `170`; fx avg `-0.0007` n `6`; index avg `0.0035` n `27`; metal avg `-0.0001` n `21`; unknown avg `69.8311` n `1254`
- 4h: commodity avg `-0.0642` n `13`; crypto_alt avg `0.2789` n `240`; crypto_major avg `0.046` n `8`; equity avg `0.0233` n `170`; fx avg `0.0018` n `6`; index avg `0.0215` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.2333` n `1229`
- 24h: commodity avg `-0.1001` n `13`; crypto_alt avg `3.6065` n `240`; crypto_major avg `5.3463` n `8`; equity avg `3.8298` n `170`; fx avg `0.0189` n `6`; index avg `0.3058` n `27`; metal avg `0.11` n `21`; unknown avg `237.5784` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
