# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T01:37:28.264680+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1126` n `13`; crypto_alt avg `-0.0336` n `240`; crypto_major avg `-0.1718` n `8`; equity avg `-0.1984` n `169`; fx avg `0.0247` n `6`; index avg `-0.0269` n `27`; metal avg `0.0341` n `21`; unknown avg `1.3785` n `1274`
- 1h: commodity avg `0.0973` n `13`; crypto_alt avg `0.5232` n `240`; crypto_major avg `0.4321` n `8`; equity avg `0.0541` n `169`; fx avg `0.0219` n `6`; index avg `-0.0179` n `27`; metal avg `0.0484` n `21`; unknown avg `0.6561` n `1258`
- 4h: commodity avg `-0.1585` n `13`; crypto_alt avg `-0.2351` n `240`; crypto_major avg `-0.4604` n `8`; equity avg `-0.9204` n `169`; fx avg `0.0378` n `6`; index avg `-0.1073` n `27`; metal avg `-0.2052` n `21`; unknown avg `239.3824` n `1200`
- 24h: commodity avg `0.2244` n `13`; crypto_alt avg `-1.1331` n `240`; crypto_major avg `-2.7274` n `8`; equity avg `-4.1264` n `169`; fx avg `-0.1129` n `6`; index avg `-0.4697` n `27`; metal avg `-0.9575` n `21`; unknown avg `576.5924` n `1012`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1546`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
