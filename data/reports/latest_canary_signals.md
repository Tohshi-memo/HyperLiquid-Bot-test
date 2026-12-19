# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T07:22:30.812263+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `0.0702` n `240`; crypto_major avg `0.1089` n `8`; equity avg `0.0242` n `170`; fx avg `0.0` n `6`; index avg `0.0069` n `27`; metal avg `-0.0033` n `21`; unknown avg `-0.0725` n `1282`
- 1h: commodity avg `-0.0165` n `13`; crypto_alt avg `0.1571` n `240`; crypto_major avg `0.3912` n `8`; equity avg `0.0549` n `170`; fx avg `-0.0023` n `6`; index avg `0.0042` n `27`; metal avg `-0.0015` n `21`; unknown avg `0.0804` n `1252`
- 4h: commodity avg `-0.1276` n `13`; crypto_alt avg `0.5941` n `240`; crypto_major avg `0.8341` n `8`; equity avg `0.0695` n `170`; fx avg `-0.007` n `6`; index avg `0.0018` n `27`; metal avg `-0.0059` n `21`; unknown avg `-0.1213` n `1212`
- 24h: commodity avg `-0.0643` n `13`; crypto_alt avg `3.7782` n `240`; crypto_major avg `5.632` n `8`; equity avg `3.8047` n `170`; fx avg `-0.0266` n `6`; index avg `0.2834` n `27`; metal avg `0.1081` n `21`; unknown avg `215.5492` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
