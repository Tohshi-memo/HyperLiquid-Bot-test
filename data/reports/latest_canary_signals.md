# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T10:22:28.276575+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.039` n `13`; crypto_alt avg `0.4275` n `240`; crypto_major avg `0.1427` n `8`; equity avg `-0.0426` n `169`; fx avg `-0.0193` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0796` n `21`; unknown avg `0.1421` n `1280`
- 1h: commodity avg `0.1062` n `13`; crypto_alt avg `0.4176` n `240`; crypto_major avg `0.1515` n `8`; equity avg `-0.1006` n `169`; fx avg `-0.0103` n `6`; index avg `-0.0218` n `27`; metal avg `-0.0264` n `21`; unknown avg `0.0288` n `1262`
- 4h: commodity avg `0.0598` n `13`; crypto_alt avg `-0.2861` n `240`; crypto_major avg `-0.898` n `8`; equity avg `-0.056` n `169`; fx avg `0.0281` n `6`; index avg `0.0036` n `27`; metal avg `-0.2692` n `21`; unknown avg `0.1813` n `1204`
- 24h: commodity avg `0.1813` n `13`; crypto_alt avg `0.3931` n `240`; crypto_major avg `-0.3329` n `8`; equity avg `0.5566` n `169`; fx avg `0.1057` n `6`; index avg `-0.0405` n `27`; metal avg `-0.4652` n `21`; unknown avg `43.8367` n `1146`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1601`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
