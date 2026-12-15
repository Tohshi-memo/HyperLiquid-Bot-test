# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T05:37:28.109486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.5071` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1077` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0253` n `13`; crypto_alt avg `-0.0315` n `240`; crypto_major avg `-0.1485` n `8`; equity avg `-0.0693` n `169`; fx avg `-0.0127` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0488` n `21`; unknown avg `0.1282` n `1273`
- 1h: commodity avg `0.0202` n `13`; crypto_alt avg `-0.0972` n `240`; crypto_major avg `-0.3063` n `8`; equity avg `0.2591` n `169`; fx avg `0.0158` n `6`; index avg `0.0627` n `27`; metal avg `0.0323` n `21`; unknown avg `7.1265` n `1253`
- 4h: commodity avg `0.1831` n `13`; crypto_alt avg `-0.1645` n `240`; crypto_major avg `-1.0858` n `8`; equity avg `0.4213` n `169`; fx avg `0.0868` n `6`; index avg `0.0219` n `27`; metal avg `0.2915` n `21`; unknown avg `1.5363` n `1227`
- 24h: commodity avg `-0.3458` n `13`; crypto_alt avg `-4.3678` n `240`; crypto_major avg `-4.2641` n `8`; equity avg `-1.2066` n `169`; fx avg `0.0791` n `6`; index avg `-0.1884` n `27`; metal avg `-0.2867` n `21`; unknown avg `259.8216` n `969`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
