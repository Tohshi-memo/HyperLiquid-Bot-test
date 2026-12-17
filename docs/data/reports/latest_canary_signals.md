# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T15:22:51.583481+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0331` n `13`; crypto_alt avg `-0.2152` n `240`; crypto_major avg `-0.5378` n `8`; equity avg `-0.2184` n `170`; fx avg `0.0192` n `6`; index avg `-0.008` n `27`; metal avg `-0.0184` n `21`; unknown avg `0.1391` n `1278`
- 1h: commodity avg `-0.0941` n `13`; crypto_alt avg `0.7272` n `240`; crypto_major avg `0.9201` n `8`; equity avg `1.2834` n `170`; fx avg `0.0172` n `6`; index avg `0.1589` n `27`; metal avg `-0.0641` n `21`; unknown avg `0.4643` n `1258`
- 4h: commodity avg `-0.3362` n `13`; crypto_alt avg `0.9357` n `240`; crypto_major avg `0.4032` n `8`; equity avg `1.2508` n `170`; fx avg `-0.1139` n `6`; index avg `0.1279` n `27`; metal avg `0.0396` n `21`; unknown avg `0.5881` n `1248`
- 24h: commodity avg `0.3996` n `13`; crypto_alt avg `5.1102` n `240`; crypto_major avg `5.7063` n `8`; equity avg `5.2349` n `170`; fx avg `-0.2147` n `6`; index avg `0.4872` n `27`; metal avg `0.733` n `21`; unknown avg `4.4246` n `1100`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1384`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1304`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
