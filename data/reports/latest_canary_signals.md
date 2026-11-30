# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T08:07:25.844220+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0188` n `13`; crypto_alt avg `0.0903` n `239`; crypto_major avg `0.1278` n `8`; equity avg `0.0378` n `168`; fx avg `-0.0138` n `6`; index avg `0.0059` n `27`; metal avg `0.0346` n `21`; unknown avg `0.0074` n `1225`
- 1h: commodity avg `-0.1285` n `13`; crypto_alt avg `-0.1096` n `239`; crypto_major avg `-0.228` n `8`; equity avg `-0.102` n `168`; fx avg `-0.048` n `6`; index avg `0.0125` n `27`; metal avg `-0.0361` n `21`; unknown avg `0.2405` n `1225`
- 4h: commodity avg `-0.0513` n `13`; crypto_alt avg `0.0687` n `239`; crypto_major avg `-0.3374` n `8`; equity avg `0.4999` n `168`; fx avg `-0.0449` n `6`; index avg `0.102` n `27`; metal avg `-0.09` n `21`; unknown avg `3.4045` n `1203`
- 24h: commodity avg `0.0989` n `13`; crypto_alt avg `1.4236` n `239`; crypto_major avg `1.8501` n `8`; equity avg `2.3133` n `168`; fx avg `-0.1322` n `6`; index avg `0.347` n `27`; metal avg `0.063` n `20`; unknown avg `189.9064` n `944`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1451`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
