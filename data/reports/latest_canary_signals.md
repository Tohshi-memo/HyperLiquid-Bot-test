# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T07:07:50.368136+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0082` n `13`; crypto_alt avg `0.0251` n `240`; crypto_major avg `0.0585` n `8`; equity avg `-0.0001` n `170`; fx avg `-0.0016` n `6`; index avg `0.0026` n `27`; metal avg `0.0004` n `21`; unknown avg `-0.0457` n `1256`
- 1h: commodity avg `-0.0133` n `13`; crypto_alt avg `0.0415` n `240`; crypto_major avg `0.0962` n `8`; equity avg `0.0534` n `170`; fx avg `-0.0053` n `6`; index avg `0.0004` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.0152` n `1248`
- 4h: commodity avg `-0.1111` n `13`; crypto_alt avg `0.4841` n `240`; crypto_major avg `0.6831` n `8`; equity avg `0.1057` n `170`; fx avg `-0.0064` n `6`; index avg `0.0086` n `27`; metal avg `0.0029` n `21`; unknown avg `0.0417` n `1212`
- 24h: commodity avg `-0.0502` n `13`; crypto_alt avg `3.7095` n `240`; crypto_major avg `5.5303` n `8`; equity avg `3.9667` n `170`; fx avg `-0.0269` n `6`; index avg `0.3158` n `27`; metal avg `0.1` n `21`; unknown avg `215.3772` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
