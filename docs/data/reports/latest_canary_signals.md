# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T03:07:30.169638+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `0.0805` n `240`; crypto_major avg `-0.111` n `8`; equity avg `0.1199` n `169`; fx avg `0.0136` n `6`; index avg `0.0269` n `27`; metal avg `0.0103` n `21`; unknown avg `1.06` n `1263`
- 1h: commodity avg `0.0332` n `13`; crypto_alt avg `0.0688` n `240`; crypto_major avg `-0.3451` n `8`; equity avg `0.4234` n `169`; fx avg `0.0414` n `6`; index avg `0.048` n `27`; metal avg `0.2003` n `21`; unknown avg `0.3635` n `1263`
- 4h: commodity avg `-0.1726` n `13`; crypto_alt avg `-0.0757` n `240`; crypto_major avg `0.3207` n `8`; equity avg `0.1012` n `169`; fx avg `0.1158` n `6`; index avg `-0.0686` n `27`; metal avg `0.2753` n `21`; unknown avg `0.6906` n `1249`
- 24h: commodity avg `-0.4052` n `13`; crypto_alt avg `-4.2592` n `240`; crypto_major avg `-3.6229` n `8`; equity avg `-1.5523` n `169`; fx avg `0.0597` n `6`; index avg `-0.2069` n `27`; metal avg `-0.4266` n `21`; unknown avg `253.2634` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
