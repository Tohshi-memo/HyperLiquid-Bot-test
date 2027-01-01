# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T03:07:34.083933+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.81` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `0.1579` n `240`; crypto_major avg `0.2488` n `8`; equity avg `0.0157` n `212`; fx avg `0.0091` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0091` n `21`; unknown avg `1.4151` n `1479`
- 1h: commodity avg `-0.0293` n `13`; crypto_alt avg `0.4247` n `240`; crypto_major avg `0.3858` n `8`; equity avg `0.082` n `212`; fx avg `0.0147` n `6`; index avg `0.0092` n `27`; metal avg `0.0371` n `21`; unknown avg `4.2053` n `1483`
- 4h: commodity avg `-0.0818` n `13`; crypto_alt avg `0.3587` n `240`; crypto_major avg `0.1369` n `8`; equity avg `0.1269` n `212`; fx avg `0.039` n `6`; index avg `0.0123` n `27`; metal avg `-0.063` n `21`; unknown avg `3.5869` n `1386`
- 24h: commodity avg `0.497` n `13`; crypto_alt avg `-1.7453` n `240`; crypto_major avg `-1.6299` n `8`; equity avg `-1.3733` n `212`; fx avg `-0.0117` n `6`; index avg `-0.1609` n `27`; metal avg `0.0964` n `21`; unknown avg `0.3789` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
