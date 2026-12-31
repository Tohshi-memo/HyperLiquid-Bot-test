# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T23:22:28.572600+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.2657` n `240`; crypto_major avg `-0.3042` n `8`; equity avg `-0.0366` n `212`; fx avg `-0.0016` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0116` n `21`; unknown avg `1.4935` n `1504`
- 1h: commodity avg `0.0864` n `13`; crypto_alt avg `-0.3788` n `240`; crypto_major avg `-0.7658` n `8`; equity avg `-0.0571` n `212`; fx avg `0.003` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0193` n `21`; unknown avg `2.2857` n `1478`
- 4h: commodity avg `0.0628` n `13`; crypto_alt avg `0.2245` n `240`; crypto_major avg `0.1584` n `8`; equity avg `0.3681` n `212`; fx avg `0.0063` n `6`; index avg `0.0344` n `27`; metal avg `-0.0362` n `21`; unknown avg `0.1096` n `1204`
- 24h: commodity avg `0.9565` n `13`; crypto_alt avg `-0.4524` n `240`; crypto_major avg `0.1789` n `8`; equity avg `-0.9813` n `212`; fx avg `-0.1209` n `6`; index avg `-0.1084` n `27`; metal avg `1.3217` n `21`; unknown avg `2.2069` n `1127`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1427`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1305`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
