# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T15:07:23.827902+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.01` n `13`; crypto_alt avg `0.0688` n `240`; crypto_major avg `-0.13` n `8`; equity avg `-0.0988` n `169`; fx avg `-0.0052` n `6`; index avg `-0.0129` n `27`; metal avg `0.0096` n `21`; unknown avg `0.1031` n `1251`
- 1h: commodity avg `0.0051` n `13`; crypto_alt avg `-0.0336` n `240`; crypto_major avg `0.1183` n `8`; equity avg `0.7162` n `169`; fx avg `-0.0065` n `6`; index avg `0.0685` n `27`; metal avg `0.0433` n `21`; unknown avg `0.2907` n `1255`
- 4h: commodity avg `0.0516` n `13`; crypto_alt avg `1.4465` n `240`; crypto_major avg `1.1758` n `8`; equity avg `0.7944` n `169`; fx avg `0.0002` n `6`; index avg `0.113` n `27`; metal avg `0.053` n `21`; unknown avg `0.3706` n `1243`
- 24h: commodity avg `0.1242` n `13`; crypto_alt avg `7.4698` n `240`; crypto_major avg `7.8288` n `8`; equity avg `1.9955` n `169`; fx avg `0.0522` n `6`; index avg `0.1064` n `27`; metal avg `0.142` n `21`; unknown avg `115.0496` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
