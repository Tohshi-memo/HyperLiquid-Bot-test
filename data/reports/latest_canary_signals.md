# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T20:52:33.185415+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `0.0869` n `240`; crypto_major avg `-0.1628` n `8`; equity avg `-0.0465` n `170`; fx avg `-0.0028` n `6`; index avg `-0.0008` n `27`; metal avg `0.0231` n `21`; unknown avg `1.8397` n `1278`
- 1h: commodity avg `0.0579` n `13`; crypto_alt avg `0.3779` n `240`; crypto_major avg `0.1752` n `8`; equity avg `0.5629` n `170`; fx avg `0.0086` n `6`; index avg `0.058` n `27`; metal avg `0.1062` n `21`; unknown avg `11.0191` n `1254`
- 4h: commodity avg `0.2697` n `13`; crypto_alt avg `1.1323` n `240`; crypto_major avg `1.5915` n `8`; equity avg `1.9295` n `170`; fx avg `-0.0091` n `6`; index avg `0.2193` n `27`; metal avg `0.2908` n `21`; unknown avg `12.6251` n `1254`
- 24h: commodity avg `0.9056` n `13`; crypto_alt avg `-0.8221` n `240`; crypto_major avg `-2.6498` n `8`; equity avg `3.0486` n `170`; fx avg `-0.0492` n `6`; index avg `0.3299` n `27`; metal avg `-0.3294` n `21`; unknown avg `6.2531` n `1147`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0502`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
