# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T08:37:45.980090+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0717` n `13`; crypto_alt avg `-0.0749` n `240`; crypto_major avg `-0.0629` n `8`; equity avg `-0.0725` n `212`; fx avg `-0.0009` n `6`; index avg `-0.0155` n `27`; metal avg `-0.0229` n `21`; unknown avg `8.5216` n `1547`
- 1h: commodity avg `0.1724` n `13`; crypto_alt avg `-0.1635` n `240`; crypto_major avg `-0.1614` n `8`; equity avg `-0.1537` n `212`; fx avg `-0.0035` n `6`; index avg `-0.0381` n `27`; metal avg `-0.0328` n `21`; unknown avg `15.8284` n `1363`
- 4h: commodity avg `0.5496` n `13`; crypto_alt avg `-0.3844` n `240`; crypto_major avg `-0.645` n `8`; equity avg `-0.8088` n `212`; fx avg `0.0026` n `6`; index avg `-0.129` n `27`; metal avg `-0.0443` n `21`; unknown avg `7.5424` n `1337`
- 24h: commodity avg `1.8462` n `13`; crypto_alt avg `-4.388` n `240`; crypto_major avg `-4.0792` n `8`; equity avg `-2.2907` n `212`; fx avg `-0.0264` n `6`; index avg `-0.3305` n `27`; metal avg `-0.229` n `21`; unknown avg `8.5747` n `1043`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2387`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1524`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1399`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
