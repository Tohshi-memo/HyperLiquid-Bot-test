# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T15:22:41.911206+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.491` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1687` n `13`; crypto_alt avg `0.5611` n `240`; crypto_major avg `0.5658` n `8`; equity avg `0.6164` n `169`; fx avg `-0.0006` n `6`; index avg `0.0465` n `27`; metal avg `0.0357` n `21`; unknown avg `1.23` n `1271`
- 1h: commodity avg `-0.27` n `13`; crypto_alt avg `-0.5716` n `240`; crypto_major avg `-0.8185` n `8`; equity avg `-0.4134` n `169`; fx avg `-0.028` n `6`; index avg `0.042` n `27`; metal avg `-0.2914` n `21`; unknown avg `0.8746` n `1259`
- 4h: commodity avg `-0.5155` n `13`; crypto_alt avg `-0.678` n `240`; crypto_major avg `-1.465` n `8`; equity avg `-0.4125` n `169`; fx avg `-0.0693` n `6`; index avg `0.026` n `27`; metal avg `-0.3842` n `21`; unknown avg `11.523` n `1247`
- 24h: commodity avg `-1.4589` n `13`; crypto_alt avg `-1.7517` n `240`; crypto_major avg `-3.4141` n `8`; equity avg `-2.5559` n `169`; fx avg `-0.0925` n `6`; index avg `-0.3165` n `27`; metal avg `-0.6888` n `21`; unknown avg `6.3792` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
