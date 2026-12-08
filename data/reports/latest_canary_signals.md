# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T19:22:45.099720+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7096` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0774` n `13`; crypto_alt avg `-0.0573` n `240`; crypto_major avg `-0.0483` n `8`; equity avg `0.1339` n `169`; fx avg `-0.0017` n `6`; index avg `0.0214` n `27`; metal avg `0.0284` n `21`; unknown avg `2.8211` n `1273`
- 1h: commodity avg `0.0503` n `13`; crypto_alt avg `-0.3111` n `240`; crypto_major avg `0.0787` n `8`; equity avg `0.4065` n `169`; fx avg `-0.0075` n `6`; index avg `0.0611` n `27`; metal avg `0.0323` n `21`; unknown avg `6.8738` n `1257`
- 4h: commodity avg `0.0737` n `13`; crypto_alt avg `0.6362` n `240`; crypto_major avg `1.7241` n `8`; equity avg `0.987` n `169`; fx avg `0.0293` n `6`; index avg `0.0755` n `27`; metal avg `0.0145` n `21`; unknown avg `26.9558` n `1238`
- 24h: commodity avg `0.0929` n `13`; crypto_alt avg `1.0877` n `240`; crypto_major avg `0.2917` n `8`; equity avg `4.8088` n `169`; fx avg `0.116` n `6`; index avg `0.1726` n `27`; metal avg `-0.0324` n `21`; unknown avg `11.0242` n `1128`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
