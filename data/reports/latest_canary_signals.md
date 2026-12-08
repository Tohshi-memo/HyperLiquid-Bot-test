# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T12:07:32.733376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0467` n `13`; crypto_alt avg `-0.0332` n `240`; crypto_major avg `-0.0037` n `8`; equity avg `-0.176` n `169`; fx avg `0.0081` n `6`; index avg `-0.0079` n `27`; metal avg `-0.061` n `21`; unknown avg `0.5946` n `1238`
- 1h: commodity avg `-0.1671` n `13`; crypto_alt avg `-0.0794` n `240`; crypto_major avg `0.1595` n `8`; equity avg `-0.0231` n `169`; fx avg `-0.0442` n `6`; index avg `0.0211` n `27`; metal avg `-0.051` n `21`; unknown avg `0.7519` n `1240`
- 4h: commodity avg `-0.0804` n `13`; crypto_alt avg `0.5116` n `240`; crypto_major avg `0.7349` n `8`; equity avg `-0.2425` n `169`; fx avg `-0.0503` n `6`; index avg `0.0055` n `27`; metal avg `-0.1235` n `21`; unknown avg `3.4134` n `1222`
- 24h: commodity avg `-0.4444` n `13`; crypto_alt avg `1.542` n `240`; crypto_major avg `-0.7124` n `8`; equity avg `3.2335` n `169`; fx avg `0.0612` n `6`; index avg `0.0462` n `27`; metal avg `-0.0829` n `21`; unknown avg `15.9053` n `1126`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
