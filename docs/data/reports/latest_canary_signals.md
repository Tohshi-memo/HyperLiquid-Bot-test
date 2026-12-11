# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T00:22:30.403364+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4223` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1254` n `13`; crypto_alt avg `0.0426` n `240`; crypto_major avg `0.0448` n `8`; equity avg `-0.0497` n `169`; fx avg `-0.0022` n `6`; index avg `0.0064` n `27`; metal avg `-0.0212` n `21`; unknown avg `1.801` n `1264`
- 1h: commodity avg `-0.2295` n `13`; crypto_alt avg `-0.0368` n `240`; crypto_major avg `-0.3625` n `8`; equity avg `-0.7403` n `169`; fx avg `0.0322` n `6`; index avg `-0.0936` n `27`; metal avg `-0.1933` n `21`; unknown avg `48.75` n `1242`
- 4h: commodity avg `-0.4039` n `13`; crypto_alt avg `-1.147` n `240`; crypto_major avg `-1.5861` n `8`; equity avg `-1.7868` n `169`; fx avg `0.0081` n `6`; index avg `-0.1638` n `27`; metal avg `-0.3891` n `21`; unknown avg `144.0857` n `1136`
- 24h: commodity avg `-0.1762` n `13`; crypto_alt avg `-2.4697` n `240`; crypto_major avg `-4.373` n `8`; equity avg `-5.8473` n `169`; fx avg `-0.1461` n `6`; index avg `-0.6247` n `27`; metal avg `-1.4624` n `21`; unknown avg `577.0164` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
