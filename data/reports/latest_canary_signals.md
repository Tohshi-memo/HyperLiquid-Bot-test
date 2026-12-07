# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T08:07:27.223590+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `0.1274` n `240`; crypto_major avg `0.2328` n `8`; equity avg `0.0978` n `169`; fx avg `0.0034` n `6`; index avg `0.0004` n `27`; metal avg `0.051` n `21`; unknown avg `47.2202` n `1228`
- 1h: commodity avg `-0.0583` n `13`; crypto_alt avg `-0.2161` n `240`; crypto_major avg `-0.3415` n `8`; equity avg `0.0888` n `169`; fx avg `-0.0162` n `6`; index avg `0.0124` n `27`; metal avg `0.0754` n `21`; unknown avg `373.0354` n `1232`
- 4h: commodity avg `-0.0729` n `13`; crypto_alt avg `1.023` n `240`; crypto_major avg `1.2468` n `8`; equity avg `-0.0064` n `169`; fx avg `-0.0158` n `6`; index avg `0.001` n `27`; metal avg `0.0367` n `21`; unknown avg `27.1399` n `1190`
- 24h: commodity avg `0.1293` n `13`; crypto_alt avg `4.9342` n `240`; crypto_major avg `5.613` n `8`; equity avg `0.0861` n `169`; fx avg `-0.0999` n `6`; index avg `0.0638` n `27`; metal avg `0.1028` n `21`; unknown avg `337.866` n `993`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
