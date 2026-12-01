# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T11:37:36.928543+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.0039` n `239`; crypto_major avg `-0.0187` n `8`; equity avg `0.2711` n `168`; fx avg `0.0126` n `6`; index avg `0.0166` n `27`; metal avg `0.0173` n `21`; unknown avg `-0.0015` n `1267`
- 1h: commodity avg `-0.0807` n `13`; crypto_alt avg `0.1695` n `239`; crypto_major avg `0.2758` n `8`; equity avg `0.7011` n `168`; fx avg `-0.007` n `6`; index avg `0.0608` n `27`; metal avg `0.1252` n `21`; unknown avg `-0.0205` n `1263`
- 4h: commodity avg `-0.0921` n `13`; crypto_alt avg `0.3338` n `239`; crypto_major avg `0.6002` n `8`; equity avg `1.9147` n `168`; fx avg `0.069` n `6`; index avg `0.1469` n `27`; metal avg `0.2994` n `21`; unknown avg `7.5489` n `1237`
- 24h: commodity avg `-0.1613` n `13`; crypto_alt avg `2.6873` n `239`; crypto_major avg `2.8682` n `8`; equity avg `3.1014` n `168`; fx avg `0.0231` n `6`; index avg `0.2428` n `27`; metal avg `0.1717` n `21`; unknown avg `1.0083` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
