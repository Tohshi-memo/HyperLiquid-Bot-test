# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T01:07:36.053073+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0354` n `13`; crypto_alt avg `-0.0182` n `240`; crypto_major avg `-0.1282` n `8`; equity avg `-0.4009` n `169`; fx avg `0.0109` n `6`; index avg `-0.0352` n `27`; metal avg `-0.1417` n `21`; unknown avg `0.6328` n `1258`
- 1h: commodity avg `-0.0916` n `13`; crypto_alt avg `-0.7432` n `240`; crypto_major avg `-0.9253` n `8`; equity avg `-1.0139` n `169`; fx avg `-0.0362` n `6`; index avg `-0.115` n `27`; metal avg `-0.1987` n `21`; unknown avg `1.5544` n `1252`
- 4h: commodity avg `-0.0562` n `13`; crypto_alt avg `0.2274` n `240`; crypto_major avg `-0.57` n `8`; equity avg `-0.0013` n `169`; fx avg `-0.0523` n `6`; index avg `-0.0676` n `27`; metal avg `-0.3504` n `21`; unknown avg `0.5007` n `1170`
- 24h: commodity avg `-0.2149` n `13`; crypto_alt avg `0.6423` n `240`; crypto_major avg `2.9036` n `8`; equity avg `2.8063` n `169`; fx avg `0.0502` n `6`; index avg `0.1374` n `27`; metal avg `0.5869` n `21`; unknown avg `153.2458` n `1006`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
