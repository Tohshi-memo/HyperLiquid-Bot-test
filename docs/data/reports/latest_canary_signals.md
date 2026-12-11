# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T03:22:40.839388+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.022` n `13`; crypto_alt avg `-0.0124` n `240`; crypto_major avg `-0.1313` n `8`; equity avg `0.0135` n `169`; fx avg `-0.0179` n `6`; index avg `0.0152` n `27`; metal avg `0.0172` n `21`; unknown avg `0.9411` n `1270`
- 1h: commodity avg `-0.0682` n `13`; crypto_alt avg `-0.4002` n `240`; crypto_major avg `-0.5528` n `8`; equity avg `0.1019` n `169`; fx avg `-0.0225` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0757` n `21`; unknown avg `1.5641` n `1258`
- 4h: commodity avg `-0.3006` n `13`; crypto_alt avg `-0.3631` n `240`; crypto_major avg `-0.5339` n `8`; equity avg `-0.7859` n `169`; fx avg `0.0548` n `6`; index avg `-0.1312` n `27`; metal avg `-0.3682` n `21`; unknown avg `39.1984` n `1240`
- 24h: commodity avg `-0.063` n `13`; crypto_alt avg `-2.5365` n `240`; crypto_major avg `-3.6362` n `8`; equity avg `-4.3715` n `169`; fx avg `-0.1175` n `6`; index avg `-0.5585` n `27`; metal avg `-1.3358` n `21`; unknown avg `576.4126` n `1012`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
