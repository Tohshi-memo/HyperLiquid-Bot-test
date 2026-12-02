# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T08:07:31.822726+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0809` n `13`; crypto_alt avg `0.5094` n `240`; crypto_major avg `0.5316` n `8`; equity avg `0.3351` n `168`; fx avg `0.0173` n `6`; index avg `0.0368` n `27`; metal avg `0.0944` n `21`; unknown avg `0.1772` n `1233`
- 1h: commodity avg `0.094` n `13`; crypto_alt avg `0.6748` n `240`; crypto_major avg `0.9255` n `8`; equity avg `0.34` n `168`; fx avg `0.0139` n `6`; index avg `0.0282` n `27`; metal avg `0.1683` n `21`; unknown avg `2.0378` n `1235`
- 4h: commodity avg `0.1589` n `13`; crypto_alt avg `0.6762` n `240`; crypto_major avg `0.9054` n `8`; equity avg `-0.2001` n `168`; fx avg `0.0253` n `6`; index avg `-0.027` n `27`; metal avg `0.2461` n `21`; unknown avg `166.6488` n `1210`
- 24h: commodity avg `1.1112` n `13`; crypto_alt avg `-0.2192` n `240`; crypto_major avg `-0.0286` n `8`; equity avg `0.7377` n `168`; fx avg `-0.0235` n `6`; index avg `0.0844` n `27`; metal avg `-0.0356` n `21`; unknown avg `1.4307` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0482`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0471`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0411`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0399`, n `668`, weak_sample_signal
