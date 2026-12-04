# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T01:09:32.338155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.285` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.2171` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0611` n `13`; crypto_alt avg `0.5673` n `240`; crypto_major avg `0.6924` n `8`; equity avg `0.5219` n `169`; fx avg `-0.0015` n `6`; index avg `0.0185` n `27`; metal avg `0.1471` n `21`; unknown avg `0.2241` n `1247`
- 1h: commodity avg `0.0546` n `13`; crypto_alt avg `0.4744` n `240`; crypto_major avg `1.2597` n `8`; equity avg `1.0655` n `169`; fx avg `-0.044` n `6`; index avg `0.1065` n `27`; metal avg `0.2238` n `21`; unknown avg `0.4566` n `1247`
- 4h: commodity avg `0.0467` n `13`; crypto_alt avg `1.2804` n `240`; crypto_major avg `2.3317` n `8`; equity avg `1.3378` n `169`; fx avg `-0.0637` n `6`; index avg `0.0871` n `27`; metal avg `0.1146` n `21`; unknown avg `40.1473` n `1237`
- 24h: commodity avg `-0.3986` n `13`; crypto_alt avg `-1.9059` n `240`; crypto_major avg `-2.952` n `8`; equity avg `3.9851` n `169`; fx avg `-0.1779` n `6`; index avg `0.3272` n `27`; metal avg `0.6867` n `21`; unknown avg `208.4986` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0481`, n `668`, weak_sample_signal
