# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T12:07:26.021148+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0163` n `13`; crypto_alt avg `0.0776` n `240`; crypto_major avg `-0.017` n `8`; equity avg `-0.0324` n `212`; fx avg `-0.0021` n `6`; index avg `0.0052` n `27`; metal avg `-0.009` n `21`; unknown avg `0.0978` n `1506`
- 1h: commodity avg `0.0632` n `13`; crypto_alt avg `0.0106` n `240`; crypto_major avg `-0.0161` n `8`; equity avg `-0.013` n `212`; fx avg `-0.0019` n `6`; index avg `0.0026` n `27`; metal avg `0.0333` n `21`; unknown avg `0.7857` n `1502`
- 4h: commodity avg `0.9103` n `13`; crypto_alt avg `0.2646` n `240`; crypto_major avg `0.4766` n `8`; equity avg `0.0248` n `212`; fx avg `-0.0174` n `6`; index avg `0.0002` n `27`; metal avg `0.0316` n `21`; unknown avg `1.1385` n `1491`
- 24h: commodity avg `2.7623` n `13`; crypto_alt avg `-4.7928` n `240`; crypto_major avg `-4.0839` n `8`; equity avg `-2.2065` n `212`; fx avg `-0.0285` n `6`; index avg `-0.32` n `27`; metal avg `-0.1839` n `21`; unknown avg `1.9487` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.33`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1909`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1862`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1764`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
