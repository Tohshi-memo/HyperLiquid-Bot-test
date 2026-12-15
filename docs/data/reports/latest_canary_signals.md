# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T02:37:33.026387+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0313` n `13`; crypto_alt avg `0.219` n `240`; crypto_major avg `0.1888` n `8`; equity avg `0.254` n `169`; fx avg `0.0081` n `6`; index avg `0.0259` n `27`; metal avg `0.1381` n `21`; unknown avg `3.3207` n `1279`
- 1h: commodity avg `0.0102` n `13`; crypto_alt avg `-0.0714` n `240`; crypto_major avg `0.1083` n `8`; equity avg `0.379` n `169`; fx avg `-0.005` n `6`; index avg `0.0222` n `27`; metal avg `0.1409` n `21`; unknown avg `2.8355` n `1265`
- 4h: commodity avg `-0.0452` n `13`; crypto_alt avg `-0.7182` n `240`; crypto_major avg `-0.2827` n `8`; equity avg `-0.0846` n `169`; fx avg `0.0858` n `6`; index avg `-0.0628` n `27`; metal avg `0.1625` n `21`; unknown avg `3.63` n `1247`
- 24h: commodity avg `-0.4528` n `13`; crypto_alt avg `-4.5993` n `240`; crypto_major avg `-3.8878` n `8`; equity avg `-2.0363` n `169`; fx avg `0.0271` n `6`; index avg `-0.2565` n `27`; metal avg `-0.6141` n `21`; unknown avg `252.8588` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1692`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1451`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
