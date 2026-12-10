# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T06:22:26.837189+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0184` n `13`; crypto_alt avg `0.1` n `240`; crypto_major avg `0.0814` n `8`; equity avg `0.0299` n `169`; fx avg `-0.004` n `6`; index avg `0.0104` n `27`; metal avg `-0.0217` n `21`; unknown avg `0.3199` n `1274`
- 1h: commodity avg `-0.0112` n `13`; crypto_alt avg `0.1361` n `240`; crypto_major avg `0.1569` n `8`; equity avg `-0.1227` n `169`; fx avg `-0.0101` n `6`; index avg `0.0014` n `27`; metal avg `-0.1893` n `21`; unknown avg `1.5232` n `1236`
- 4h: commodity avg `-0.0004` n `13`; crypto_alt avg `1.2169` n `240`; crypto_major avg `0.3992` n `8`; equity avg `0.389` n `169`; fx avg `0.0139` n `6`; index avg `0.0493` n `27`; metal avg `0.2061` n `21`; unknown avg `1.0727` n `1222`
- 24h: commodity avg `-0.284` n `13`; crypto_alt avg `2.0804` n `240`; crypto_major avg `2.6318` n `8`; equity avg `2.3356` n `169`; fx avg `0.0608` n `6`; index avg `0.1445` n `27`; metal avg `0.1026` n `21`; unknown avg `399.4831` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
