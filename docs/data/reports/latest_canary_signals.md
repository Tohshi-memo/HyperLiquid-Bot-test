# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T09:37:49.539729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0246` n `13`; crypto_alt avg `-0.039` n `240`; crypto_major avg `0.0016` n `8`; equity avg `-0.0069` n `206`; fx avg `0.0085` n `6`; index avg `-0.0011` n `27`; metal avg `-0.002` n `21`; unknown avg `0.1194` n `1508`
- 1h: commodity avg `-0.0533` n `13`; crypto_alt avg `-0.0098` n `240`; crypto_major avg `-0.2614` n `8`; equity avg `0.1546` n `206`; fx avg `0.0248` n `6`; index avg `0.012` n `27`; metal avg `-0.0581` n `21`; unknown avg `0.4051` n `1482`
- 4h: commodity avg `-0.295` n `13`; crypto_alt avg `0.5318` n `240`; crypto_major avg `-0.1223` n `8`; equity avg `-0.0794` n `206`; fx avg `-0.0658` n `6`; index avg `-0.0408` n `27`; metal avg `-0.1598` n `21`; unknown avg `117.7653` n `1404`
- 24h: commodity avg `-1.0362` n `13`; crypto_alt avg `1.283` n `240`; crypto_major avg `-0.7437` n `8`; equity avg `-1.0325` n `206`; fx avg `-0.1993` n `6`; index avg `-0.0669` n `27`; metal avg `-0.7956` n `21`; unknown avg `1.3893` n `1071`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1699`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1594`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
