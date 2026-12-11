# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T07:07:27.515844+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0418` n `13`; crypto_alt avg `-0.257` n `240`; crypto_major avg `-0.2162` n `8`; equity avg `-0.1328` n `169`; fx avg `0.0115` n `6`; index avg `-0.0119` n `27`; metal avg `-0.0504` n `21`; unknown avg `-0.1736` n `1256`
- 1h: commodity avg `-0.0323` n `13`; crypto_alt avg `-0.2424` n `240`; crypto_major avg `0.1075` n `8`; equity avg `0.0898` n `169`; fx avg `0.0012` n `6`; index avg `-0.0207` n `27`; metal avg `0.0725` n `21`; unknown avg `0.0022` n `1250`
- 4h: commodity avg `-0.3223` n `13`; crypto_alt avg `-0.0827` n `240`; crypto_major avg `-0.0909` n `8`; equity avg `0.2636` n `169`; fx avg `-0.0702` n `6`; index avg `-0.0291` n `27`; metal avg `0.2081` n `21`; unknown avg `-0.317` n `1198`
- 24h: commodity avg `-0.3767` n `13`; crypto_alt avg `-3.3837` n `240`; crypto_major avg `-3.7957` n `8`; equity avg `-4.2652` n `169`; fx avg `-0.1688` n `6`; index avg `-0.618` n `27`; metal avg `-1.1291` n `21`; unknown avg `567.77` n `1028`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1619`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1412`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1368`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
