# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T19:37:28.042806+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.04` n `13`; crypto_alt avg `0.0926` n `240`; crypto_major avg `-0.0293` n `8`; equity avg `0.1808` n `169`; fx avg `-0.0345` n `6`; index avg `0.0287` n `27`; metal avg `-0.0003` n `21`; unknown avg `-0.4848` n `1274`
- 1h: commodity avg `0.0117` n `13`; crypto_alt avg `0.1582` n `240`; crypto_major avg `0.0008` n `8`; equity avg `0.2372` n `169`; fx avg `-0.0704` n `6`; index avg `0.0276` n `27`; metal avg `-0.0945` n `21`; unknown avg `-0.4419` n `1258`
- 4h: commodity avg `-0.029` n `13`; crypto_alt avg `-0.2677` n `240`; crypto_major avg `-0.355` n `8`; equity avg `-1.4812` n `169`; fx avg `-0.0607` n `6`; index avg `-0.1717` n `27`; metal avg `-0.313` n `21`; unknown avg `-0.0734` n `1248`
- 24h: commodity avg `0.2092` n `13`; crypto_alt avg `0.7626` n `240`; crypto_major avg `-1.4068` n `8`; equity avg `-2.2843` n `169`; fx avg `-0.1278` n `6`; index avg `-0.291` n `27`; metal avg `-0.4982` n `21`; unknown avg `75.3666` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
