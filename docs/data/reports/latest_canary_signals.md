# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T12:37:28.916420+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0822` n `13`; crypto_alt avg `0.0138` n `240`; crypto_major avg `0.0813` n `8`; equity avg `-0.036` n `188`; fx avg `-0.0075` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0462` n `21`; unknown avg `-0.3204` n `1362`
- 1h: commodity avg `-0.0378` n `13`; crypto_alt avg `-0.4351` n `240`; crypto_major avg `-0.3224` n `8`; equity avg `-0.0307` n `188`; fx avg `0.0177` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0253` n `21`; unknown avg `0.3617` n `1328`
- 4h: commodity avg `0.0261` n `13`; crypto_alt avg `-0.2536` n `240`; crypto_major avg `0.2458` n `8`; equity avg `-0.1473` n `188`; fx avg `0.0109` n `6`; index avg `-0.056` n `27`; metal avg `-0.106` n `21`; unknown avg `-0.3121` n `1220`
- 24h: commodity avg `0.8926` n `13`; crypto_alt avg `-1.3431` n `240`; crypto_major avg `-0.3275` n `8`; equity avg `-2.6038` n `187`; fx avg `0.0706` n `6`; index avg `-0.3101` n `27`; metal avg `-0.4818` n `21`; unknown avg `-0.4851` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
