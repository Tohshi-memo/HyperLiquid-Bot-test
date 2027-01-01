# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T10:22:29.195540+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0156` n `13`; crypto_alt avg `0.1629` n `240`; crypto_major avg `0.0504` n `8`; equity avg `0.0068` n `212`; fx avg `-0.0041` n `6`; index avg `-0.0008` n `27`; metal avg `0.003` n `21`; unknown avg `-0.0322` n `1501`
- 1h: commodity avg `-0.0589` n `13`; crypto_alt avg `0.4261` n `240`; crypto_major avg `0.5151` n `8`; equity avg `-0.0055` n `212`; fx avg `-0.0028` n `6`; index avg `0.0002` n `27`; metal avg `0.0064` n `21`; unknown avg `1.0782` n `1479`
- 4h: commodity avg `-0.0384` n `13`; crypto_alt avg `0.7265` n `240`; crypto_major avg `0.7983` n `8`; equity avg `-0.0334` n `212`; fx avg `-0.006` n `6`; index avg `-0.004` n `27`; metal avg `0.0098` n `21`; unknown avg `1.097` n `1415`
- 24h: commodity avg `-0.016` n `13`; crypto_alt avg `-1.2066` n `240`; crypto_major avg `-0.9833` n `8`; equity avg `-0.6377` n `212`; fx avg `-0.0947` n `6`; index avg `-0.0669` n `27`; metal avg `0.1786` n `21`; unknown avg `0.0207` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1506`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
