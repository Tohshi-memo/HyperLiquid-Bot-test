# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T16:52:37.270298+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.0751` n `240`; crypto_major avg `-0.0163` n `8`; equity avg `0.0695` n `169`; fx avg `0.0441` n `6`; index avg `-0.0085` n `27`; metal avg `0.0354` n `21`; unknown avg `-0.2391` n `1274`
- 1h: commodity avg `-0.0695` n `13`; crypto_alt avg `-0.1855` n `240`; crypto_major avg `0.1108` n `8`; equity avg `-0.7069` n `169`; fx avg `0.0649` n `6`; index avg `-0.0886` n `27`; metal avg `-0.051` n `21`; unknown avg `1.4165` n `1248`
- 4h: commodity avg `0.0152` n `13`; crypto_alt avg `-0.7875` n `240`; crypto_major avg `-0.7939` n `8`; equity avg `-1.4003` n `169`; fx avg `-0.0259` n `6`; index avg `-0.1976` n `27`; metal avg `-0.4589` n `21`; unknown avg `0.6836` n `1246`
- 24h: commodity avg `0.1075` n `13`; crypto_alt avg `-1.0217` n `240`; crypto_major avg `-3.0448` n `8`; equity avg `-1.7539` n `169`; fx avg `-0.0548` n `6`; index avg `-0.2625` n `27`; metal avg `-0.5997` n `21`; unknown avg `76.6828` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
