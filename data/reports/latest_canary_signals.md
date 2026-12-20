# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T15:52:41.796479+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0036` n `13`; crypto_alt avg `-0.06` n `240`; crypto_major avg `0.1565` n `8`; equity avg `0.0854` n `170`; fx avg `0.0041` n `6`; index avg `0.0019` n `27`; metal avg `0.0084` n `21`; unknown avg `1.3` n `1289`
- 1h: commodity avg `0.0065` n `13`; crypto_alt avg `0.0792` n `240`; crypto_major avg `0.6332` n `8`; equity avg `0.162` n `170`; fx avg `0.0067` n `6`; index avg `0.0012` n `27`; metal avg `0.0047` n `21`; unknown avg `0.4262` n `1269`
- 4h: commodity avg `0.037` n `13`; crypto_alt avg `-0.3061` n `240`; crypto_major avg `-0.4637` n `8`; equity avg `-0.0716` n `170`; fx avg `0.0195` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0006` n `21`; unknown avg `1.2829` n `1261`
- 24h: commodity avg `0.0546` n `13`; crypto_alt avg `-1.5693` n `240`; crypto_major avg `-1.2248` n `8`; equity avg `-0.6156` n `170`; fx avg `0.0053` n `6`; index avg `-0.0443` n `27`; metal avg `-0.0355` n `21`; unknown avg `0.6699` n `990`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
