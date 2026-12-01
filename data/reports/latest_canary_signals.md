# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T00:37:25.914047+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0098` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6378` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0406` n `13`; crypto_alt avg `0.1031` n `239`; crypto_major avg `0.0997` n `8`; equity avg `-0.1071` n `168`; fx avg `0.0149` n `6`; index avg `-0.0034` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.0659` n `1253`
- 1h: commodity avg `0.0217` n `13`; crypto_alt avg `-0.5994` n `239`; crypto_major avg `-0.5425` n `8`; equity avg `-0.3527` n `168`; fx avg `-0.0097` n `6`; index avg `-0.0441` n `27`; metal avg `-0.1261` n `21`; unknown avg `0.5198` n `1223`
- 4h: commodity avg `0.0141` n `13`; crypto_alt avg `1.3855` n `239`; crypto_major avg `1.8885` n `8`; equity avg `0.2507` n `168`; fx avg `0.0211` n `6`; index avg `-0.0247` n `27`; metal avg `-0.1213` n `21`; unknown avg `15.596` n `1175`
- 24h: commodity avg `-0.254` n `13`; crypto_alt avg `1.1612` n `239`; crypto_major avg `0.6749` n `8`; equity avg `2.1075` n `168`; fx avg `-0.2954` n `6`; index avg `0.215` n `27`; metal avg `-0.5815` n `21`; unknown avg `104.349` n `1059`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0512`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0442`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.042`, n `668`, weak_sample_signal
