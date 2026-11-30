# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T11:52:30.183705+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0202` n `13`; crypto_alt avg `-0.1656` n `239`; crypto_major avg `-0.1562` n `8`; equity avg `-0.2354` n `168`; fx avg `0.0001` n `6`; index avg `-0.0231` n `27`; metal avg `-0.0505` n `21`; unknown avg `46.9964` n `1265`
- 1h: commodity avg `-0.0953` n `13`; crypto_alt avg `-0.3644` n `239`; crypto_major avg `-0.5278` n `8`; equity avg `-0.3306` n `168`; fx avg `-0.0114` n `6`; index avg `-0.0413` n `27`; metal avg `-0.1182` n `21`; unknown avg `124.394` n `1237`
- 4h: commodity avg `-0.0685` n `13`; crypto_alt avg `-0.0966` n `239`; crypto_major avg `-0.4689` n `8`; equity avg `-0.3346` n `168`; fx avg `-0.0261` n `6`; index avg `-0.0515` n `27`; metal avg `-0.1336` n `21`; unknown avg `131.2181` n `1167`
- 24h: commodity avg `0.0544` n `13`; crypto_alt avg `1.8932` n `239`; crypto_major avg `1.7553` n `8`; equity avg `2.0656` n `168`; fx avg `-0.1281` n `6`; index avg `0.3043` n `27`; metal avg `-0.0651` n `20`; unknown avg `8.2467` n `1020`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1446`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
