# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T09:09:41.796131+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1067` n `13`; crypto_alt avg `-0.0403` n `240`; crypto_major avg `-0.156` n `8`; equity avg `0.0573` n `168`; fx avg `0.0183` n `6`; index avg `0.0185` n `27`; metal avg `0.0447` n `21`; unknown avg `9.4996` n `1253`
- 1h: commodity avg `-0.0796` n `13`; crypto_alt avg `-0.3139` n `240`; crypto_major avg `-0.7067` n `8`; equity avg `-0.2643` n `168`; fx avg `0.0438` n `6`; index avg `-0.0288` n `27`; metal avg `0.035` n `21`; unknown avg `169.7043` n `1249`
- 4h: commodity avg `0.0669` n `13`; crypto_alt avg `0.1829` n `240`; crypto_major avg `-0.15` n `8`; equity avg `-0.1994` n `168`; fx avg `0.0908` n `6`; index avg `-0.039` n `27`; metal avg `0.1713` n `21`; unknown avg `9.6701` n `1208`
- 24h: commodity avg `1.0709` n `13`; crypto_alt avg `-0.8469` n `240`; crypto_major avg `-1.2333` n `8`; equity avg `0.2397` n `168`; fx avg `0.0209` n `6`; index avg `0.0388` n `27`; metal avg `-0.0881` n `21`; unknown avg `3.181` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0516`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0514`, n `668`, weak_sample_signal
