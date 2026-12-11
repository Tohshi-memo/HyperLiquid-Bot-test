# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T13:22:26.941562+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0716` n `13`; crypto_alt avg `0.0495` n `240`; crypto_major avg `0.0754` n `8`; equity avg `0.2429` n `169`; fx avg `-0.0212` n `6`; index avg `0.0267` n `27`; metal avg `0.0585` n `21`; unknown avg `0.2196` n `1273`
- 1h: commodity avg `0.3396` n `13`; crypto_alt avg `0.2523` n `240`; crypto_major avg `-0.159` n `8`; equity avg `-0.04` n `169`; fx avg `0.0` n `6`; index avg `-0.0178` n `27`; metal avg `-0.0404` n `21`; unknown avg `2.2663` n `1261`
- 4h: commodity avg `-0.0903` n `13`; crypto_alt avg `1.3055` n `240`; crypto_major avg `0.2393` n `8`; equity avg `1.6915` n `169`; fx avg `-0.0318` n `6`; index avg `0.1727` n `27`; metal avg `0.1129` n `21`; unknown avg `1.7406` n `1247`
- 24h: commodity avg `-0.8888` n `13`; crypto_alt avg `-1.5037` n `240`; crypto_major avg `-3.2619` n `8`; equity avg `-2.6987` n `169`; fx avg `-0.0987` n `6`; index avg `-0.4351` n `27`; metal avg `-0.7443` n `21`; unknown avg `476.254` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
