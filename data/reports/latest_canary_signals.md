# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T04:52:23.010145+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.1823` n `240`; crypto_major avg `0.0784` n `8`; equity avg `0.0543` n `169`; fx avg `-0.0011` n `6`; index avg `0.005` n `27`; metal avg `0.0762` n `21`; unknown avg `-0.09` n `1276`
- 1h: commodity avg `0.0146` n `13`; crypto_alt avg `0.4703` n `240`; crypto_major avg `0.2541` n `8`; equity avg `0.2257` n `169`; fx avg `-0.0054` n `6`; index avg `0.0069` n `27`; metal avg `0.1295` n `21`; unknown avg `-0.0129` n `1248`
- 4h: commodity avg `-0.1296` n `13`; crypto_alt avg `0.5898` n `240`; crypto_major avg `-0.3976` n `8`; equity avg `-0.9973` n `169`; fx avg `0.0289` n `6`; index avg `-0.044` n `27`; metal avg `-0.1974` n `21`; unknown avg `2.9316` n `1244`
- 24h: commodity avg `-0.2774` n `13`; crypto_alt avg `1.742` n `240`; crypto_major avg `2.7449` n `8`; equity avg `2.7177` n `169`; fx avg `0.0612` n `6`; index avg `0.1645` n `27`; metal avg `0.1367` n `21`; unknown avg `151.8873` n `1008`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
