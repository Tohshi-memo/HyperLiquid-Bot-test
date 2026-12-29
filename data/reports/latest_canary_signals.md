# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T09:22:30.254290+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0448` n `13`; crypto_alt avg `0.1058` n `240`; crypto_major avg `0.0276` n `8`; equity avg `-0.0506` n `206`; fx avg `-0.0013` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0277` n `21`; unknown avg `-0.1318` n `1409`
- 1h: commodity avg `0.0487` n `13`; crypto_alt avg `0.3324` n `240`; crypto_major avg `0.2092` n `8`; equity avg `-0.2093` n `206`; fx avg `0.0281` n `6`; index avg `-0.0382` n `27`; metal avg `0.1029` n `21`; unknown avg `6.2566` n `1374`
- 4h: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.34` n `240`; crypto_major avg `-0.7707` n `8`; equity avg `-0.1818` n `206`; fx avg `0.0456` n `6`; index avg `-0.0274` n `27`; metal avg `0.3446` n `21`; unknown avg `1.6422` n `1300`
- 24h: commodity avg `-0.3145` n `13`; crypto_alt avg `1.9293` n `240`; crypto_major avg `0.9398` n `8`; equity avg `1.7242` n `206`; fx avg `-0.0919` n `6`; index avg `0.1389` n `27`; metal avg `0.5755` n `21`; unknown avg `289.8471` n `1040`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
