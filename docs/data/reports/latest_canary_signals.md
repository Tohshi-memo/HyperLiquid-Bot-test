# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T05:37:24.389446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0087` n `13`; crypto_alt avg `-0.0066` n `239`; crypto_major avg `-0.1437` n `8`; equity avg `-0.1095` n `168`; fx avg `-0.01` n `6`; index avg `0.0031` n `27`; metal avg `-0.0291` n `21`; unknown avg `0.764` n `1265`
- 1h: commodity avg `0.0184` n `13`; crypto_alt avg `-0.1149` n `239`; crypto_major avg `-0.0722` n `8`; equity avg `-0.0655` n `168`; fx avg `-0.0118` n `6`; index avg `0.0196` n `27`; metal avg `-0.1637` n `21`; unknown avg `1.841` n `1257`
- 4h: commodity avg `0.3419` n `13`; crypto_alt avg `0.5764` n `239`; crypto_major avg `1.3196` n `8`; equity avg `1.0569` n `168`; fx avg `-0.1635` n `6`; index avg `0.1376` n `27`; metal avg `-0.0816` n `21`; unknown avg `3.2697` n `1237`
- 24h: commodity avg `0.1614` n `13`; crypto_alt avg `0.9316` n `239`; crypto_major avg `2.1092` n `8`; equity avg `1.9159` n `168`; fx avg `-0.1021` n `6`; index avg `0.2834` n `27`; metal avg `-0.0151` n `20`; unknown avg `187.8212` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
