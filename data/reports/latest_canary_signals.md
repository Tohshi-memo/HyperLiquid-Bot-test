# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T19:07:36.828012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `-0.0362` n `240`; crypto_major avg `0.1372` n `8`; equity avg `-0.0429` n `169`; fx avg `0.01` n `6`; index avg `-0.0046` n `27`; metal avg `0.016` n `21`; unknown avg `162.3515` n `1251`
- 1h: commodity avg `-0.0291` n `13`; crypto_alt avg `-0.3375` n `240`; crypto_major avg `-0.2537` n `8`; equity avg `0.1392` n `169`; fx avg `0.0025` n `6`; index avg `0.0131` n `27`; metal avg `-0.0055` n `21`; unknown avg `132.0873` n `1251`
- 4h: commodity avg `-0.0292` n `13`; crypto_alt avg `0.02` n `240`; crypto_major avg `0.8352` n `8`; equity avg `0.3486` n `169`; fx avg `0.025` n `6`; index avg `0.0662` n `27`; metal avg `0.0555` n `21`; unknown avg `44.6476` n `1207`
- 24h: commodity avg `0.1078` n `13`; crypto_alt avg `5.9571` n `240`; crypto_major avg `7.4233` n `8`; equity avg `2.017` n `169`; fx avg `0.0616` n `6`; index avg `0.13` n `27`; metal avg `0.1883` n `21`; unknown avg `30.1673` n `1079`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1394`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
