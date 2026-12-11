# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T01:22:28.132513+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.029` n `13`; crypto_alt avg `0.0465` n `240`; crypto_major avg `0.0221` n `8`; equity avg `0.0117` n `169`; fx avg `0.0029` n `6`; index avg `-0.0075` n `27`; metal avg `-0.092` n `21`; unknown avg `-0.1129` n `1272`
- 1h: commodity avg `0.0407` n `13`; crypto_alt avg `0.5069` n `240`; crypto_major avg `0.8135` n `8`; equity avg `0.3265` n `169`; fx avg `0.0171` n `6`; index avg `0.0249` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.5214` n `1258`
- 4h: commodity avg `-0.3024` n `13`; crypto_alt avg `-0.0951` n `240`; crypto_major avg `-0.0774` n `8`; equity avg `-0.6525` n `169`; fx avg `0.0404` n `6`; index avg `-0.0713` n `27`; metal avg `-0.2823` n `21`; unknown avg `240.6639` n `1194`
- 24h: commodity avg `0.0105` n `13`; crypto_alt avg `-1.268` n `240`; crypto_major avg `-2.9033` n `8`; equity avg `-4.4119` n `169`; fx avg `-0.1137` n `6`; index avg `-0.494` n `27`; metal avg `-1.0569` n `21`; unknown avg `575.4487` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1546`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1407`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
