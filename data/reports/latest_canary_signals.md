# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T06:37:27.721744+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `0.1462` n `240`; crypto_major avg `0.1141` n `8`; equity avg `0.0485` n `169`; fx avg `0.0107` n `6`; index avg `0.0066` n `27`; metal avg `-0.0038` n `21`; unknown avg `-0.0707` n `1267`
- 1h: commodity avg `0.0056` n `13`; crypto_alt avg `-0.16` n `240`; crypto_major avg `-0.1205` n `8`; equity avg `-0.0666` n `169`; fx avg `0.0086` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0069` n `21`; unknown avg `38.4871` n `1231`
- 4h: commodity avg `0.0275` n `13`; crypto_alt avg `-0.3267` n `240`; crypto_major avg `0.1132` n `8`; equity avg `0.0317` n `169`; fx avg `0.0098` n `6`; index avg `0.0063` n `27`; metal avg `0.0234` n `21`; unknown avg `5.2041` n `1217`
- 24h: commodity avg `0.0869` n `13`; crypto_alt avg `-0.3718` n `240`; crypto_major avg `-0.2626` n `8`; equity avg `-0.1502` n `169`; fx avg `0.0511` n `6`; index avg `-0.0911` n `27`; metal avg `-0.0219` n `21`; unknown avg `252.78` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
