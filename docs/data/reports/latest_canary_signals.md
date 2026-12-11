# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T14:22:26.478422+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0702` n `13`; crypto_alt avg `0.1357` n `240`; crypto_major avg `0.347` n `8`; equity avg `0.1432` n `169`; fx avg `-0.0088` n `6`; index avg `0.0152` n `27`; metal avg `0.1174` n `21`; unknown avg `12.1685` n `1273`
- 1h: commodity avg `-0.1828` n `13`; crypto_alt avg `-0.2923` n `240`; crypto_major avg `-0.3948` n `8`; equity avg `-0.1338` n `169`; fx avg `-0.0332` n `6`; index avg `-0.0222` n `27`; metal avg `-0.0966` n `21`; unknown avg `12.7442` n `1261`
- 4h: commodity avg `-0.2737` n `13`; crypto_alt avg `0.2226` n `240`; crypto_major avg `-0.6511` n `8`; equity avg `0.1779` n `169`; fx avg `-0.0575` n `6`; index avg `0.0046` n `27`; metal avg `0.0163` n `21`; unknown avg `12.1932` n `1249`
- 24h: commodity avg `-1.2136` n `13`; crypto_alt avg `-1.6232` n `240`; crypto_major avg `-3.6207` n `8`; equity avg `-2.1563` n `169`; fx avg `-0.0906` n `6`; index avg `-0.3682` n `27`; metal avg `-0.6132` n `21`; unknown avg `6.9827` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
