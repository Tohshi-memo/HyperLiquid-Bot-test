# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T04:22:29.619033+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0404` n `13`; crypto_alt avg `0.4158` n `240`; crypto_major avg `0.3428` n `8`; equity avg `0.0796` n `169`; fx avg `0.0007` n `6`; index avg `0.0101` n `27`; metal avg `0.0337` n `21`; unknown avg `0.08` n `1262`
- 1h: commodity avg `-0.0679` n `13`; crypto_alt avg `0.6868` n `240`; crypto_major avg `0.6416` n `8`; equity avg `0.2888` n `169`; fx avg `-0.0168` n `6`; index avg `0.0062` n `27`; metal avg `0.0246` n `21`; unknown avg `3.2578` n `1236`
- 4h: commodity avg `-0.1379` n `13`; crypto_alt avg `0.3565` n `240`; crypto_major avg `0.4678` n `8`; equity avg `0.2465` n `169`; fx avg `0.0058` n `6`; index avg `-0.0318` n `27`; metal avg `-0.1518` n `21`; unknown avg `1.4618` n `1234`
- 24h: commodity avg `-0.1429` n `13`; crypto_alt avg `-2.1398` n `240`; crypto_major avg `-3.0258` n `8`; equity avg `-4.2418` n `169`; fx avg `-0.1327` n `6`; index avg `-0.5627` n `27`; metal avg `-1.3534` n `21`; unknown avg `582.4109` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1382`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1279`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
