# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T01:52:35.187711+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0147` n `13`; crypto_alt avg `0.1704` n `240`; crypto_major avg `-0.0661` n `8`; equity avg `0.2565` n `169`; fx avg `0.0271` n `6`; index avg `0.0186` n `27`; metal avg `-0.0351` n `21`; unknown avg `39.5068` n `1265`
- 1h: commodity avg `0.063` n `13`; crypto_alt avg `-0.0827` n `240`; crypto_major avg `-0.4686` n `8`; equity avg `0.2658` n `169`; fx avg `0.0449` n `6`; index avg `-0.0168` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.0481` n `1237`
- 4h: commodity avg `0.0383` n `13`; crypto_alt avg `-0.7962` n `240`; crypto_major avg `-0.699` n `8`; equity avg `0.7681` n `169`; fx avg `-0.0255` n `6`; index avg `0.0338` n `27`; metal avg `0.0297` n `21`; unknown avg `39.0878` n `1223`
- 24h: commodity avg `-0.3481` n `13`; crypto_alt avg `-2.8205` n `240`; crypto_major avg `-4.3101` n `8`; equity avg `2.975` n `169`; fx avg `-0.1089` n `6`; index avg `0.2272` n `27`; metal avg `0.376` n `21`; unknown avg `220.1584` n `1014`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
