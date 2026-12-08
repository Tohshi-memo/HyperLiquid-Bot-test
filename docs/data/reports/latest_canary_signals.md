# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T19:37:28.830253+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6638` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0086` n `13`; crypto_alt avg `-0.2383` n `240`; crypto_major avg `-0.1287` n `8`; equity avg `-0.2901` n `169`; fx avg `0.0076` n `6`; index avg `-0.0355` n `27`; metal avg `-0.0025` n `21`; unknown avg `7.0352` n `1271`
- 1h: commodity avg `0.1141` n `13`; crypto_alt avg `-0.3702` n `240`; crypto_major avg `-0.1968` n `8`; equity avg `0.1428` n `169`; fx avg `0.0014` n `6`; index avg `0.0334` n `27`; metal avg `0.055` n `21`; unknown avg `7.4737` n `1259`
- 4h: commodity avg `0.1276` n `13`; crypto_alt avg `0.4818` n `240`; crypto_major avg `1.7598` n `8`; equity avg `0.8015` n `169`; fx avg `0.0318` n `6`; index avg `0.0668` n `27`; metal avg `0.096` n `21`; unknown avg `27.3959` n `1240`
- 24h: commodity avg `0.2569` n `13`; crypto_alt avg `0.791` n `240`; crypto_major avg `0.2311` n `8`; equity avg `4.8172` n `169`; fx avg `0.1322` n `6`; index avg `0.1612` n `27`; metal avg `-0.0417` n `21`; unknown avg `12.076` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
