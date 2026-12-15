# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T00:37:23.918884+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.8694` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.848` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5858` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0378` n `13`; crypto_alt avg `0.0594` n `240`; crypto_major avg `0.1457` n `8`; equity avg `0.1927` n `169`; fx avg `-0.0138` n `6`; index avg `0.0163` n `27`; metal avg `-0.0134` n `21`; unknown avg `0.3469` n `1279`
- 1h: commodity avg `0.0168` n `13`; crypto_alt avg `-0.2964` n `240`; crypto_major avg `-0.1381` n `8`; equity avg `0.2247` n `169`; fx avg `0.0265` n `6`; index avg `-0.0295` n `27`; metal avg `0.0937` n `21`; unknown avg `0.5903` n `1251`
- 4h: commodity avg `-0.0966` n `13`; crypto_alt avg `-1.7161` n `240`; crypto_major avg `-1.8533` n `8`; equity avg `-0.2675` n `169`; fx avg `0.0126` n `6`; index avg `-0.0053` n `27`; metal avg `0.0161` n `21`; unknown avg `0.399` n `1201`
- 24h: commodity avg `-0.2675` n `13`; crypto_alt avg `-3.6556` n `240`; crypto_major avg `-3.6544` n `8`; equity avg `-1.7146` n `169`; fx avg `-0.0804` n `6`; index avg `-0.1648` n `27`; metal avg `-0.8877` n `21`; unknown avg `203.5295` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.142`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
