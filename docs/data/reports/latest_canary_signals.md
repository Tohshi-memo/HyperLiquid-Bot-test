# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T10:52:27.998058+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0141` n `13`; crypto_alt avg `-0.0392` n `240`; crypto_major avg `0.0906` n `8`; equity avg `0.0151` n `169`; fx avg `-0.0028` n `6`; index avg `0.0029` n `27`; metal avg `-0.0033` n `21`; unknown avg `-0.077` n `1277`
- 1h: commodity avg `0.0876` n `13`; crypto_alt avg `-0.0326` n `240`; crypto_major avg `0.1831` n `8`; equity avg `0.0376` n `169`; fx avg `-0.0072` n `6`; index avg `-0.0021` n `27`; metal avg `0.007` n `21`; unknown avg `-0.1585` n `1263`
- 4h: commodity avg `0.0686` n `13`; crypto_alt avg `-0.3047` n `240`; crypto_major avg `0.0098` n `8`; equity avg `-0.0222` n `169`; fx avg `-0.012` n `6`; index avg `0.002` n `27`; metal avg `-0.029` n `21`; unknown avg `0.2894` n `1223`
- 24h: commodity avg `-0.523` n `13`; crypto_alt avg `-0.3187` n `240`; crypto_major avg `0.6499` n `8`; equity avg `0.3535` n `169`; fx avg `-0.1239` n `6`; index avg `0.1136` n `27`; metal avg `-0.0502` n `21`; unknown avg `5.385` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1686`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
