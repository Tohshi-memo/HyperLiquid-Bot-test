# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T20:07:42.329421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.018` n `13`; crypto_alt avg `-0.0703` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `0.235` n `168`; fx avg `-0.0004` n `6`; index avg `0.0218` n `27`; metal avg `0.0377` n `21`; unknown avg `14.4171` n `1245`
- 1h: commodity avg `-0.1148` n `13`; crypto_alt avg `-0.0494` n `240`; crypto_major avg `0.3084` n `8`; equity avg `0.2751` n `168`; fx avg `0.0034` n `6`; index avg `0.012` n `27`; metal avg `0.0529` n `21`; unknown avg `29.5459` n `1251`
- 4h: commodity avg `0.0422` n `13`; crypto_alt avg `-0.1564` n `240`; crypto_major avg `0.3052` n `8`; equity avg `0.8906` n `168`; fx avg `-0.03` n `6`; index avg `0.0633` n `27`; metal avg `0.121` n `21`; unknown avg `179.8663` n `1211`
- 24h: commodity avg `0.2187` n `13`; crypto_alt avg `-1.0143` n `240`; crypto_major avg `-0.8833` n `8`; equity avg `0.1837` n `168`; fx avg `-0.0664` n `6`; index avg `0.0104` n `27`; metal avg `0.7608` n `21`; unknown avg `153.8939` n `1094`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0497`, n `668`, weak_sample_signal
