# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T16:37:40.850912+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.3746` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.884` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.5923` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.7952` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0195` n `13`; crypto_alt avg `-0.5054` n `240`; crypto_major avg `-0.4731` n `8`; equity avg `-0.2519` n `169`; fx avg `0.0018` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0311` n `21`; unknown avg `-0.3649` n `1279`
- 1h: commodity avg `0.0739` n `13`; crypto_alt avg `-0.5662` n `240`; crypto_major avg `-0.545` n `8`; equity avg `-0.6234` n `169`; fx avg `-0.0351` n `6`; index avg `-0.0437` n `27`; metal avg `-0.1121` n `21`; unknown avg `-0.2932` n `1253`
- 4h: commodity avg `0.3796` n `13`; crypto_alt avg `-2.0902` n `240`; crypto_major avg `-2.995` n `8`; equity avg `-1.1998` n `169`; fx avg `-0.0016` n `6`; index avg `-0.111` n `27`; metal avg `-0.4027` n `21`; unknown avg `0.632` n `1251`
- 24h: commodity avg `0.7492` n `13`; crypto_alt avg `-1.5304` n `240`; crypto_major avg `-3.1119` n `8`; equity avg `-0.298` n `169`; fx avg `-0.0319` n `6`; index avg `-0.0663` n `27`; metal avg `-0.6835` n `21`; unknown avg `0.8865` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1438`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
