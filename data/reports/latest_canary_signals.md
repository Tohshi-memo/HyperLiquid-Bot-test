# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T04:22:25.323188+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `0.3562` n `240`; crypto_major avg `0.2619` n `8`; equity avg `-0.0731` n `168`; fx avg `0.0004` n `6`; index avg `-0.0281` n `27`; metal avg `0.0556` n `21`; unknown avg `0.2763` n `1264`
- 1h: commodity avg `0.0045` n `13`; crypto_alt avg `0.6689` n `240`; crypto_major avg `0.51` n `8`; equity avg `0.2975` n `168`; fx avg `-0.015` n `6`; index avg `-0.0183` n `27`; metal avg `0.2669` n `21`; unknown avg `4.191` n `1248`
- 4h: commodity avg `0.1377` n `13`; crypto_alt avg `0.4199` n `240`; crypto_major avg `0.2096` n `8`; equity avg `-0.9233` n `168`; fx avg `-0.0181` n `6`; index avg `-0.1222` n `27`; metal avg `0.0829` n `21`; unknown avg `5.3979` n `1250`
- 24h: commodity avg `1.0511` n `13`; crypto_alt avg `-0.7505` n `240`; crypto_major avg `-0.792` n `8`; equity avg `0.6373` n `168`; fx avg `0.0353` n `6`; index avg `0.0764` n `27`; metal avg `-0.0205` n `21`; unknown avg `384.7288` n `1108`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0504`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0457`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0448`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0443`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0432`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0426`, n `668`, weak_sample_signal
