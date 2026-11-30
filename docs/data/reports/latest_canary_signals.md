# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T03:37:39.411772+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0677` n `13`; crypto_alt avg `-0.4326` n `239`; crypto_major avg `-0.3504` n `8`; equity avg `-0.1425` n `168`; fx avg `0.0049` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0288` n `21`; unknown avg `0.0943` n `1265`
- 1h: commodity avg `0.1867` n `13`; crypto_alt avg `0.0921` n `239`; crypto_major avg `0.2569` n `8`; equity avg `0.6534` n `168`; fx avg `-0.0126` n `6`; index avg `0.057` n `27`; metal avg `0.1117` n `21`; unknown avg `4.7798` n `1257`
- 4h: commodity avg `0.2903` n `13`; crypto_alt avg `0.782` n `239`; crypto_major avg `1.2919` n `8`; equity avg `0.6821` n `168`; fx avg `-0.0589` n `6`; index avg `0.1015` n `27`; metal avg `-0.0588` n `21`; unknown avg `858.7975` n `1225`
- 24h: commodity avg `0.1305` n `13`; crypto_alt avg `0.8799` n `239`; crypto_major avg `2.1557` n `8`; equity avg `1.7001` n `168`; fx avg `-0.0592` n `6`; index avg `0.2355` n `27`; metal avg `0.1135` n `20`; unknown avg `184.6859` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1477`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
