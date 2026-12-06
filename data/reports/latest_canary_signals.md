# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T12:07:26.025785+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0196` n `13`; crypto_alt avg `0.1668` n `240`; crypto_major avg `-0.1973` n `8`; equity avg `-0.0509` n `169`; fx avg `0.0014` n `6`; index avg `-0.0022` n `27`; metal avg `0.0` n `21`; unknown avg `0.0213` n `1239`
- 1h: commodity avg `-0.0033` n `13`; crypto_alt avg `0.2804` n `240`; crypto_major avg `-0.4892` n `8`; equity avg `-0.2136` n `169`; fx avg `-0.0071` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0074` n `21`; unknown avg `0.1956` n `1243`
- 4h: commodity avg `-0.0199` n `13`; crypto_alt avg `2.0147` n `240`; crypto_major avg `1.2166` n `8`; equity avg `0.3537` n `169`; fx avg `-0.0266` n `6`; index avg `0.0324` n `27`; metal avg `0.0301` n `21`; unknown avg `215.8041` n `1165`
- 24h: commodity avg `0.0578` n `13`; crypto_alt avg `4.6317` n `240`; crypto_major avg `4.3809` n `8`; equity avg `0.7928` n `169`; fx avg `0.0452` n `6`; index avg `-0.0263` n `27`; metal avg `0.0677` n `21`; unknown avg `68.3453` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
