# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T12:22:30.876142+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.81` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.074` n `13`; crypto_alt avg `0.0575` n `240`; crypto_major avg `0.1127` n `8`; equity avg `0.0162` n `212`; fx avg `0.0147` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0016` n `21`; unknown avg `0.2` n `1554`
- 1h: commodity avg `0.1509` n `13`; crypto_alt avg `0.0213` n `240`; crypto_major avg `0.0553` n `8`; equity avg `-0.0288` n `212`; fx avg `0.0097` n `6`; index avg `0.0074` n `27`; metal avg `0.0016` n `21`; unknown avg `0.5106` n `1502`
- 4h: commodity avg `0.955` n `13`; crypto_alt avg `0.3762` n `240`; crypto_major avg `0.661` n `8`; equity avg `0.0153` n `212`; fx avg `0.003` n `6`; index avg `0.0024` n `27`; metal avg `0.0343` n `21`; unknown avg `1.0302` n `1499`
- 24h: commodity avg `2.8521` n `13`; crypto_alt avg `-4.7291` n `240`; crypto_major avg `-3.9462` n `8`; equity avg `-2.2029` n `212`; fx avg `-0.0189` n `6`; index avg `-0.3262` n `27`; metal avg `-0.1814` n `21`; unknown avg `1.9466` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3328`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1942`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1898`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1807`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
