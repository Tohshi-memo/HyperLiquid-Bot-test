# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T00:22:39.193544+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0055` n `13`; crypto_alt avg `-0.0088` n `240`; crypto_major avg `-0.0175` n `8`; equity avg `0.0083` n `170`; fx avg `0.0` n `6`; index avg `-0.0031` n `27`; metal avg `0.0002` n `21`; unknown avg `-0.0386` n `1279`
- 1h: commodity avg `0.0008` n `13`; crypto_alt avg `0.1914` n `240`; crypto_major avg `0.2888` n `8`; equity avg `0.2203` n `170`; fx avg `-0.0013` n `6`; index avg `0.0059` n `27`; metal avg `0.0069` n `21`; unknown avg `0.4767` n `1247`
- 4h: commodity avg `-0.0112` n `13`; crypto_alt avg `0.4575` n `240`; crypto_major avg `0.846` n `8`; equity avg `0.6762` n `170`; fx avg `0.0401` n `6`; index avg `-0.0029` n `27`; metal avg `0.0281` n `21`; unknown avg `194.4931` n `1059`
- 24h: commodity avg `-0.0077` n `13`; crypto_alt avg `1.4073` n `240`; crypto_major avg `2.3099` n `8`; equity avg `3.018` n `170`; fx avg `0.0538` n `6`; index avg `0.2557` n `27`; metal avg `-0.113` n `21`; unknown avg `210.5446` n `959`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
