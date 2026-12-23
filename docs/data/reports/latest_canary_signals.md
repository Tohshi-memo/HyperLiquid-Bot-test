# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T06:22:45.017354+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0306` n `13`; crypto_alt avg `0.1577` n `240`; crypto_major avg `0.1512` n `8`; equity avg `0.0156` n `188`; fx avg `-0.0032` n `6`; index avg `-0.0116` n `27`; metal avg `-0.0058` n `21`; unknown avg `-0.0421` n `1368`
- 1h: commodity avg `0.0229` n `13`; crypto_alt avg `0.0891` n `240`; crypto_major avg `0.22` n `8`; equity avg `-0.1422` n `188`; fx avg `0.0017` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0151` n `21`; unknown avg `-0.1509` n `1330`
- 4h: commodity avg `-0.0514` n `13`; crypto_alt avg `-0.0828` n `240`; crypto_major avg `0.1805` n `8`; equity avg `0.0386` n `188`; fx avg `-0.0524` n `6`; index avg `0.0041` n `27`; metal avg `-0.2938` n `21`; unknown avg `-0.0272` n `1318`
- 24h: commodity avg `0.4884` n `13`; crypto_alt avg `1.7943` n `240`; crypto_major avg `3.242` n `8`; equity avg `-1.4139` n `188`; fx avg `-0.0119` n `6`; index avg `-0.0926` n `27`; metal avg `-0.2412` n `21`; unknown avg `3.1992` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
