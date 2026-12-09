# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T23:07:29.902917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0081` n `13`; crypto_alt avg `-0.3011` n `240`; crypto_major avg `-0.2763` n `8`; equity avg `-0.3754` n `169`; fx avg `0.0013` n `6`; index avg `-0.0711` n `27`; metal avg `-0.13` n `21`; unknown avg `0.1285` n `1216`
- 1h: commodity avg `0.0027` n `13`; crypto_alt avg `0.1835` n `240`; crypto_major avg `0.4435` n `8`; equity avg `0.3919` n `169`; fx avg `0.0092` n `6`; index avg `-0.0081` n `27`; metal avg `-0.1408` n `21`; unknown avg `0.0331` n `1214`
- 4h: commodity avg `-0.0132` n `13`; crypto_alt avg `1.6165` n `240`; crypto_major avg `1.8757` n `8`; equity avg `2.2054` n `169`; fx avg `0.0686` n `6`; index avg `0.1895` n `27`; metal avg `0.7747` n `21`; unknown avg `0.3118` n `1130`
- 24h: commodity avg `-0.1952` n `13`; crypto_alt avg `0.5201` n `240`; crypto_major avg `3.6367` n `8`; equity avg `3.4296` n `169`; fx avg `0.1168` n `6`; index avg `0.2081` n `27`; metal avg `0.6177` n `21`; unknown avg `152.0739` n `1014`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
