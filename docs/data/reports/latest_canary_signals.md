# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T12:52:30.859033+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.102` n `240`; crypto_major avg `0.0299` n `8`; equity avg `0.0041` n `170`; fx avg `-0.0016` n `6`; index avg `0.008` n `27`; metal avg `-0.0007` n `21`; unknown avg `0.4593` n `1286`
- 1h: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.0849` n `240`; crypto_major avg `-0.3743` n `8`; equity avg `-0.0276` n `170`; fx avg `-0.0018` n `6`; index avg `0.0046` n `27`; metal avg `0.0033` n `21`; unknown avg `-0.0495` n `1256`
- 4h: commodity avg `-0.0244` n `13`; crypto_alt avg `-0.2794` n `240`; crypto_major avg `-0.2531` n `8`; equity avg `-0.0753` n `170`; fx avg `-0.0056` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0024` n `21`; unknown avg `0.2322` n `1186`
- 24h: commodity avg `0.1057` n `13`; crypto_alt avg `4.2488` n `240`; crypto_major avg `5.6394` n `8`; equity avg `2.7739` n `170`; fx avg `-0.0512` n `6`; index avg `0.2006` n `27`; metal avg `0.2191` n `21`; unknown avg `3.5149` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
