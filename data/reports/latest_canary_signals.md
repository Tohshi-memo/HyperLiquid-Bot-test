# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T13:22:26.502850+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.176` n `13`; crypto_alt avg `-0.077` n `240`; crypto_major avg `-0.1173` n `8`; equity avg `-0.0254` n `169`; fx avg `0.0197` n `6`; index avg `-0.0163` n `27`; metal avg `-0.0397` n `21`; unknown avg `0.8069` n `1279`
- 1h: commodity avg `0.3849` n `13`; crypto_alt avg `0.1531` n `240`; crypto_major avg `-0.2233` n `8`; equity avg `0.4806` n `169`; fx avg `0.0277` n `6`; index avg `0.0252` n `27`; metal avg `-0.1141` n `21`; unknown avg `0.7835` n `1267`
- 4h: commodity avg `0.6041` n `13`; crypto_alt avg `0.1882` n `240`; crypto_major avg `-0.0173` n `8`; equity avg `0.6032` n `169`; fx avg `-0.1063` n `6`; index avg `0.0235` n `27`; metal avg `-0.0475` n `21`; unknown avg `4.6906` n `1250`
- 24h: commodity avg `0.5205` n `13`; crypto_alt avg `-0.5081` n `240`; crypto_major avg `-2.0744` n `8`; equity avg `0.6775` n `169`; fx avg `0.0071` n `6`; index avg `-0.0696` n `27`; metal avg `-0.4732` n `21`; unknown avg `44.9976` n `1146`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1549`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1508`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1322`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1315`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0511`, n `668`, weak_sample_signal
