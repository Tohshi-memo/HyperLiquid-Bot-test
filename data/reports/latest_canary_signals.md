# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T01:07:32.285476+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0284` n `13`; crypto_alt avg `0.1606` n `240`; crypto_major avg `0.064` n `8`; equity avg `0.0377` n `212`; fx avg `-0.0007` n `6`; index avg `0.0061` n `27`; metal avg `-0.0045` n `21`; unknown avg `-0.0913` n `1483`
- 1h: commodity avg `-0.0735` n `13`; crypto_alt avg `0.039` n `240`; crypto_major avg `-0.2025` n `8`; equity avg `0.0333` n `212`; fx avg `-0.0015` n `6`; index avg `-0.0024` n `27`; metal avg `-0.016` n `21`; unknown avg `0.3275` n `1437`
- 4h: commodity avg `0.0023` n `13`; crypto_alt avg `0.6175` n `240`; crypto_major avg `0.0536` n `8`; equity avg `-0.1107` n `212`; fx avg `0.0261` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0251` n `21`; unknown avg `1.7157` n `1340`
- 24h: commodity avg `0.6979` n `13`; crypto_alt avg `-2.5025` n `240`; crypto_major avg `-2.396` n `8`; equity avg `-1.33` n `212`; fx avg `-0.0745` n `6`; index avg `-0.1235` n `27`; metal avg `1.3182` n `21`; unknown avg `0.3645` n `1071`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
