# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T05:37:31.350797+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1919` n `13`; crypto_alt avg `-0.3274` n `240`; crypto_major avg `-0.3158` n `8`; equity avg `-0.1191` n `212`; fx avg `-0.0026` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0329` n `21`; unknown avg `0.5728` n `1505`
- 1h: commodity avg `0.308` n `13`; crypto_alt avg `-0.2444` n `240`; crypto_major avg `-0.4663` n `8`; equity avg `-0.1737` n `212`; fx avg `0.0017` n `6`; index avg `-0.0072` n `27`; metal avg `-0.0472` n `21`; unknown avg `11.0953` n `1471`
- 4h: commodity avg `0.4976` n `13`; crypto_alt avg `-1.1068` n `240`; crypto_major avg `-0.943` n `8`; equity avg `-0.4929` n `212`; fx avg `0.0048` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0513` n `21`; unknown avg `40.2551` n `1449`
- 24h: commodity avg `1.5977` n `13`; crypto_alt avg `-3.7942` n `240`; crypto_major avg `-3.494` n `8`; equity avg `-1.7056` n `212`; fx avg `-0.0328` n `6`; index avg `-0.2106` n `27`; metal avg `-0.221` n `21`; unknown avg `1.5747` n `1113`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2075`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1544`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1467`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1443`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
