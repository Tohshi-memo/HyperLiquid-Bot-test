# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T17:22:27.502869+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.6` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1411` n `13`; crypto_alt avg `0.4928` n `240`; crypto_major avg `0.3394` n `8`; equity avg `0.1246` n `212`; fx avg `0.0008` n `6`; index avg `0.0124` n `27`; metal avg `0.0187` n `21`; unknown avg `2.0124` n `1558`
- 1h: commodity avg `-0.1608` n `13`; crypto_alt avg `0.3372` n `240`; crypto_major avg `0.4795` n `8`; equity avg `0.079` n `212`; fx avg `-0.0021` n `6`; index avg `-0.0012` n `27`; metal avg `0.0272` n `21`; unknown avg `27.9386` n `1532`
- 4h: commodity avg `-0.3011` n `13`; crypto_alt avg `-0.1585` n `240`; crypto_major avg `-0.3778` n `8`; equity avg `-0.319` n `212`; fx avg `-0.0037` n `6`; index avg `-0.0524` n `27`; metal avg `-0.0903` n `21`; unknown avg `3.6228` n `1510`
- 24h: commodity avg `2.6175` n `13`; crypto_alt avg `-5.5949` n `240`; crypto_major avg `-5.0938` n `8`; equity avg `-2.4439` n `212`; fx avg `-0.0581` n `6`; index avg `-0.3434` n `27`; metal avg `-0.235` n `21`; unknown avg `2.6213` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2651`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1853`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1691`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.153`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1426`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
