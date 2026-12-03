# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T19:07:37.004255+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1706` n `13`; crypto_alt avg `0.1396` n `240`; crypto_major avg `0.1552` n `8`; equity avg `-0.0199` n `169`; fx avg `0.005` n `6`; index avg `0.0004` n `27`; metal avg `0.0708` n `21`; unknown avg `0.5446` n `1247`
- 1h: commodity avg `-0.1653` n `13`; crypto_alt avg `-0.2942` n `240`; crypto_major avg `-0.5132` n `8`; equity avg `-0.3562` n `169`; fx avg `0.0203` n `6`; index avg `-0.0373` n `27`; metal avg `0.0661` n `21`; unknown avg `5.2172` n `1253`
- 4h: commodity avg `0.1366` n `13`; crypto_alt avg `-0.9102` n `240`; crypto_major avg `0.05` n `8`; equity avg `1.2869` n `169`; fx avg `0.0205` n `6`; index avg `0.1088` n `27`; metal avg `0.0921` n `21`; unknown avg `3.6188` n `1221`
- 24h: commodity avg `-0.5371` n `13`; crypto_alt avg `-3.6581` n `240`; crypto_major avg `-6.4437` n `8`; equity avg `1.9447` n `169`; fx avg `-0.1506` n `6`; index avg `0.1734` n `27`; metal avg `0.614` n `21`; unknown avg `0.9039` n `992`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0479`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0465`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0456`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0426`, n `668`, weak_sample_signal
