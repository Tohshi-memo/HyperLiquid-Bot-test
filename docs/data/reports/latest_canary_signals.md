# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T06:52:31.177012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0289` n `13`; crypto_alt avg `0.0608` n `240`; crypto_major avg `0.0252` n `8`; equity avg `-0.043` n `169`; fx avg `0.0038` n `6`; index avg `0.0041` n `27`; metal avg `-0.0141` n `21`; unknown avg `0.1154` n `1272`
- 1h: commodity avg `-0.04` n `13`; crypto_alt avg `0.308` n `240`; crypto_major avg `-0.0444` n `8`; equity avg `0.2318` n `169`; fx avg `0.0225` n `6`; index avg `0.0157` n `27`; metal avg `-0.0217` n `21`; unknown avg `0.4198` n `1240`
- 4h: commodity avg `0.0717` n `13`; crypto_alt avg `1.3515` n `240`; crypto_major avg `1.3486` n `8`; equity avg `0.9773` n `169`; fx avg `0.0853` n `6`; index avg `0.1034` n `27`; metal avg `0.0446` n `21`; unknown avg `0.8072` n `1216`
- 24h: commodity avg `-1.1232` n `13`; crypto_alt avg `0.7176` n `240`; crypto_major avg `-2.0029` n `8`; equity avg `3.2865` n `169`; fx avg `0.1258` n `6`; index avg `0.0629` n `27`; metal avg `-0.0679` n `21`; unknown avg `174.6428` n `998`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
