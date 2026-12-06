# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T16:52:29.080038+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0296` n `13`; crypto_alt avg `-0.4551` n `240`; crypto_major avg `-0.4191` n `8`; equity avg `-0.0027` n `169`; fx avg `-0.0023` n `6`; index avg `-0.0041` n `27`; metal avg `-0.001` n `21`; unknown avg `0.1602` n `1271`
- 1h: commodity avg `-0.0161` n `13`; crypto_alt avg `0.1072` n `240`; crypto_major avg `0.4138` n `8`; equity avg `0.0945` n `169`; fx avg `-0.0038` n `6`; index avg `0.0333` n `27`; metal avg `0.022` n `21`; unknown avg `41.2518` n `1243`
- 4h: commodity avg `-0.0351` n `13`; crypto_alt avg `0.121` n `240`; crypto_major avg `0.0839` n `8`; equity avg `0.7966` n `169`; fx avg `0.0028` n `6`; index avg `0.1312` n `27`; metal avg `0.0819` n `21`; unknown avg `33.4794` n `1245`
- 24h: commodity avg `0.1348` n `13`; crypto_alt avg `7.8577` n `240`; crypto_major avg `9.2492` n `8`; equity avg `2.2894` n `169`; fx avg `0.0389` n `6`; index avg `0.1746` n `27`; metal avg `0.1536` n `21`; unknown avg `87.3489` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
