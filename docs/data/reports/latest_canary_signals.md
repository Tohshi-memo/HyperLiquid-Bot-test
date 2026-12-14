# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T04:52:31.023424+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0273` n `13`; crypto_alt avg `0.1401` n `240`; crypto_major avg `0.0562` n `8`; equity avg `0.0532` n `169`; fx avg `0.007` n `6`; index avg `0.0123` n `27`; metal avg `-0.0021` n `21`; unknown avg `-0.0674` n `1275`
- 1h: commodity avg `0.0303` n `13`; crypto_alt avg `0.075` n `240`; crypto_major avg `-0.0946` n `8`; equity avg `-0.1343` n `169`; fx avg `0.0551` n `6`; index avg `-0.0293` n `27`; metal avg `-0.0417` n `21`; unknown avg `-0.0582` n `1251`
- 4h: commodity avg `0.1107` n `13`; crypto_alt avg `0.6169` n `240`; crypto_major avg `-0.3171` n `8`; equity avg `-0.5661` n `169`; fx avg `0.0529` n `6`; index avg `-0.0512` n `27`; metal avg `-0.3706` n `21`; unknown avg `2.9717` n `1239`
- 24h: commodity avg `0.2379` n `13`; crypto_alt avg `0.2139` n `240`; crypto_major avg `-0.5144` n `8`; equity avg `-0.5881` n `169`; fx avg `0.0027` n `6`; index avg `-0.0092` n `27`; metal avg `-0.3325` n `21`; unknown avg `193.3489` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
