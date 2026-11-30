# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T18:37:44.114454+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `-0.0782` n `239`; crypto_major avg `-0.2223` n `8`; equity avg `-0.1584` n `168`; fx avg `-0.0025` n `6`; index avg `-0.0284` n `27`; metal avg `-0.0426` n `21`; unknown avg `0.6591` n `1265`
- 1h: commodity avg `-0.1439` n `13`; crypto_alt avg `-0.1455` n `239`; crypto_major avg `-0.6021` n `8`; equity avg `-0.0166` n `168`; fx avg `0.0086` n `6`; index avg `0.0282` n `27`; metal avg `0.0175` n `21`; unknown avg `0.1403` n `1263`
- 4h: commodity avg `-0.3328` n `13`; crypto_alt avg `-0.1867` n `239`; crypto_major avg `-0.7347` n `8`; equity avg `0.4205` n `168`; fx avg `-0.0472` n `6`; index avg `0.0477` n `27`; metal avg `0.0232` n `21`; unknown avg `2.2692` n `1251`
- 24h: commodity avg `-0.2744` n `13`; crypto_alt avg `-1.2082` n `239`; crypto_major avg `-1.9463` n `8`; equity avg `1.8865` n `168`; fx avg `-0.2688` n `6`; index avg `0.2403` n `27`; metal avg `-0.4193` n `20`; unknown avg `56.376` n `1021`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
