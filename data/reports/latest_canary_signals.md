# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T10:07:32.365734+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0326` n `13`; crypto_alt avg `0.1028` n `240`; crypto_major avg `0.0054` n `8`; equity avg `0.0392` n `188`; fx avg `-0.0051` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0143` n `21`; unknown avg `52.6091` n `1356`
- 1h: commodity avg `-0.1015` n `13`; crypto_alt avg `0.0415` n `240`; crypto_major avg `-0.1436` n `8`; equity avg `0.0899` n `188`; fx avg `-0.0235` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0057` n `21`; unknown avg `200.4476` n `1358`
- 4h: commodity avg `-0.519` n `13`; crypto_alt avg `0.8843` n `240`; crypto_major avg `0.4371` n `8`; equity avg `0.6426` n `188`; fx avg `0.0377` n `6`; index avg `0.0571` n `27`; metal avg `0.253` n `21`; unknown avg `151.2457` n `1292`
- 24h: commodity avg `-0.4331` n `13`; crypto_alt avg `1.6107` n `240`; crypto_major avg `2.6536` n `8`; equity avg `-0.1422` n `188`; fx avg `-0.0398` n `6`; index avg `0.0676` n `27`; metal avg `0.1796` n `21`; unknown avg `3.6691` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.177`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0504`, n `668`, weak_sample_signal
