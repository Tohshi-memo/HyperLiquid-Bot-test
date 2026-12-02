# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T09:52:32.175589+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0997` n `13`; crypto_alt avg `-0.4014` n `240`; crypto_major avg `-0.3101` n `8`; equity avg `-0.1625` n `168`; fx avg `0.0128` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0248` n `21`; unknown avg `1.0472` n `1267`
- 1h: commodity avg `0.1365` n `13`; crypto_alt avg `-0.548` n `240`; crypto_major avg `-0.7256` n `8`; equity avg `-0.2043` n `168`; fx avg `0.0399` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0104` n `21`; unknown avg `166.2116` n `1261`
- 4h: commodity avg `0.2403` n `13`; crypto_alt avg `-0.0948` n `240`; crypto_major avg `-0.3658` n `8`; equity avg `-0.1993` n `168`; fx avg `0.1075` n `6`; index avg `-0.0156` n `27`; metal avg `0.1963` n `21`; unknown avg `14.8633` n `1212`
- 24h: commodity avg `1.3701` n `13`; crypto_alt avg `-1.383` n `240`; crypto_major avg `-1.7878` n `8`; equity avg `-0.0558` n `168`; fx avg `0.0262` n `6`; index avg `0.0146` n `27`; metal avg `-0.1047` n `21`; unknown avg `3.6307` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0522`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
