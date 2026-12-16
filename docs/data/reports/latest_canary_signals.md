# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T09:37:45.271325+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.684` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6248` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `0.013` n `240`; crypto_major avg `0.0869` n `8`; equity avg `0.0778` n `169`; fx avg `-0.0016` n `6`; index avg `0.0061` n `27`; metal avg `0.0076` n `21`; unknown avg `-0.1285` n `1278`
- 1h: commodity avg `-0.108` n `13`; crypto_alt avg `-0.5768` n `240`; crypto_major avg `-0.9328` n `8`; equity avg `0.1245` n `169`; fx avg `0.0546` n `6`; index avg `0.0289` n `27`; metal avg `-0.1322` n `21`; unknown avg `-0.0155` n `1262`
- 4h: commodity avg `-0.0663` n `13`; crypto_alt avg `-1.1956` n `240`; crypto_major avg `-1.6823` n `8`; equity avg `-0.0575` n `169`; fx avg `0.0384` n `6`; index avg `0.0017` n `27`; metal avg `-0.3668` n `21`; unknown avg `0.2016` n `1186`
- 24h: commodity avg `0.0062` n `13`; crypto_alt avg `0.0299` n `240`; crypto_major avg `0.0154` n `8`; equity avg `0.6272` n `169`; fx avg `0.1458` n `6`; index avg `-0.0371` n `27`; metal avg `-0.385` n `21`; unknown avg `43.747` n `1144`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
