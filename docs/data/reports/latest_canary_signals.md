# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T09:22:49.273573+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.92` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0034` n `13`; crypto_alt avg `0.0569` n `240`; crypto_major avg `-0.0221` n `8`; equity avg `0.0392` n `212`; fx avg `0.0017` n `6`; index avg `0.0096` n `27`; metal avg `0.0108` n `21`; unknown avg `127.9494` n `1547`
- 1h: commodity avg `0.2241` n `13`; crypto_alt avg `0.194` n `240`; crypto_major avg `0.2693` n `8`; equity avg `-0.0313` n `212`; fx avg `-0.0002` n `6`; index avg `0.0026` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.2777` n `1521`
- 4h: commodity avg `0.5852` n `13`; crypto_alt avg `-0.2036` n `240`; crypto_major avg `-0.1644` n `8`; equity avg `-0.7006` n `212`; fx avg `-0.0011` n `6`; index avg `-0.1143` n `27`; metal avg `-0.0077` n `21`; unknown avg `3.2522` n `1339`
- 24h: commodity avg `1.9881` n `13`; crypto_alt avg `-4.09` n `240`; crypto_major avg `-3.8288` n `8`; equity avg `-2.2264` n `212`; fx avg `-0.0245` n `6`; index avg `-0.3136` n `27`; metal avg `-0.2031` n `21`; unknown avg `1.6942` n `1059`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2614`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1519`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1493`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
