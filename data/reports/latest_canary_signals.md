# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T21:07:25.719116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.76` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0451` n `13`; crypto_alt avg `0.0016` n `240`; crypto_major avg `-0.1398` n `8`; equity avg `-0.0291` n `212`; fx avg `-0.0014` n `6`; index avg `-0.0083` n `27`; metal avg `0.0038` n `21`; unknown avg `0.1905` n `1362`
- 1h: commodity avg `-0.0643` n `13`; crypto_alt avg `0.0242` n `240`; crypto_major avg `0.1415` n `8`; equity avg `-0.0176` n `212`; fx avg `-0.0019` n `6`; index avg `-0.004` n `27`; metal avg `0.0127` n `21`; unknown avg `3.3912` n `1364`
- 4h: commodity avg `-0.1937` n `13`; crypto_alt avg `1.2052` n `240`; crypto_major avg `1.0727` n `8`; equity avg `0.375` n `212`; fx avg `-0.0007` n `6`; index avg `0.0543` n `27`; metal avg `0.033` n `21`; unknown avg `2.8492` n `1266`
- 24h: commodity avg `1.9378` n `13`; crypto_alt avg `-3.4005` n `240`; crypto_major avg `-2.7619` n `8`; equity avg `-2.0031` n `212`; fx avg `-0.0605` n `6`; index avg `-0.2755` n `27`; metal avg `-0.1777` n `21`; unknown avg `153.69` n `1065`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2257`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1725`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1512`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
