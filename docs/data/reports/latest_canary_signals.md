# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T21:22:47.865681+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0127` n `13`; crypto_alt avg `-0.3747` n `240`; crypto_major avg `-0.1704` n `8`; equity avg `0.0047` n `212`; fx avg `-0.0039` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0122` n `21`; unknown avg `1.1197` n `1560`
- 1h: commodity avg `-0.0703` n `13`; crypto_alt avg `-0.1556` n `240`; crypto_major avg `0.1269` n `8`; equity avg `0.0007` n `212`; fx avg `-0.0024` n `6`; index avg `-0.0083` n `27`; metal avg `0.0021` n `21`; unknown avg `2.5227` n `1362`
- 4h: commodity avg `-0.0419` n `13`; crypto_alt avg `0.307` n `240`; crypto_major avg `0.5589` n `8`; equity avg `0.2543` n `212`; fx avg `-0.0054` n `6`; index avg `0.0342` n `27`; metal avg `0.0021` n `21`; unknown avg `0.9281` n `1264`
- 24h: commodity avg `1.9791` n `13`; crypto_alt avg `-2.9778` n `240`; crypto_major avg `-2.0824` n `8`; equity avg `-1.8033` n `212`; fx avg `-0.0604` n `6`; index avg `-0.2598` n `27`; metal avg `-0.1786` n `21`; unknown avg `154.1833` n `1065`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2207`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1723`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1504`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.141`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
