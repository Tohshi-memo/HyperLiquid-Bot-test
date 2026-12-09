# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T23:52:38.747774+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0071` n `13`; crypto_alt avg `0.44` n `240`; crypto_major avg `0.2414` n `8`; equity avg `0.1279` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0488` n `21`; unknown avg `0.2042` n `1272`
- 1h: commodity avg `0.0064` n `13`; crypto_alt avg `0.3723` n `240`; crypto_major avg `0.1029` n `8`; equity avg `-0.2705` n `169`; fx avg `0.0132` n `6`; index avg `-0.0552` n `27`; metal avg `-0.0643` n `21`; unknown avg `4.0759` n `1216`
- 4h: commodity avg `-0.0078` n `13`; crypto_alt avg `1.7988` n `240`; crypto_major avg `1.8741` n `8`; equity avg `2.151` n `169`; fx avg `0.0126` n `6`; index avg `0.1685` n `27`; metal avg `0.4939` n `21`; unknown avg `0.6111` n `1134`
- 24h: commodity avg `-0.1672` n `13`; crypto_alt avg `1.3779` n `240`; crypto_major avg `4.2587` n `8`; equity avg `4.0497` n `169`; fx avg `0.1296` n `6`; index avg `0.277` n `27`; metal avg `0.7274` n `21`; unknown avg `152.5955` n `1014`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
