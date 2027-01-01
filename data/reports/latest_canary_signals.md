# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T00:58:39.827038+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0022` n `13`; crypto_alt avg `-0.0294` n `240`; crypto_major avg `-0.2748` n `8`; equity avg `0.0274` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0036` n `27`; metal avg `-0.0158` n `21`; unknown avg `2.0647` n `1501`
- 1h: commodity avg `-0.1357` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `-0.1321` n `8`; equity avg `0.0596` n `212`; fx avg `0.0104` n `6`; index avg `0.0005` n `27`; metal avg `-0.0095` n `21`; unknown avg `0.7749` n `1389`
- 4h: commodity avg `-0.0045` n `13`; crypto_alt avg `0.5612` n `240`; crypto_major avg `0.1955` n `8`; equity avg `0.163` n `212`; fx avg `0.0151` n `6`; index avg `0.0132` n `27`; metal avg `-0.0069` n `21`; unknown avg `0.6854` n `1134`
- 24h: commodity avg `0.8269` n `13`; crypto_alt avg `-1.7878` n `240`; crypto_major avg `-1.4381` n `8`; equity avg `-1.1933` n `212`; fx avg `-0.0893` n `6`; index avg `-0.1193` n `27`; metal avg `1.2826` n `21`; unknown avg `0.4577` n `1071`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
