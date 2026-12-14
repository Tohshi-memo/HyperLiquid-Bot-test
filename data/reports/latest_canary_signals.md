# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T18:07:29.045756+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.045` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0313` n `13`; crypto_alt avg `-0.0233` n `240`; crypto_major avg `-0.265` n `8`; equity avg `-0.1429` n `169`; fx avg `-0.0159` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0314` n `21`; unknown avg `0.0785` n `1265`
- 1h: commodity avg `0.012` n `13`; crypto_alt avg `-0.2367` n `240`; crypto_major avg `-0.3375` n `8`; equity avg `-0.6273` n `169`; fx avg `-0.0216` n `6`; index avg `-0.056` n `27`; metal avg `-0.0366` n `21`; unknown avg `0.4814` n `1263`
- 4h: commodity avg `-0.1317` n `13`; crypto_alt avg `-1.3246` n `240`; crypto_major avg `-1.1417` n `8`; equity avg `-0.7641` n `169`; fx avg `-0.0987` n `6`; index avg `-0.0967` n `27`; metal avg `-0.4997` n `21`; unknown avg `-0.1612` n `1251`
- 24h: commodity avg `-0.0686` n `13`; crypto_alt avg `-1.3956` n `240`; crypto_major avg `-1.7435` n `8`; equity avg `-1.7185` n `169`; fx avg `-0.1296` n `6`; index avg `-0.1403` n `27`; metal avg `-0.8735` n `21`; unknown avg `1.4574` n `1021`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1745`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
