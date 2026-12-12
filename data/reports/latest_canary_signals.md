# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T12:07:26.004666+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.001` n `13`; crypto_alt avg `0.0091` n `240`; crypto_major avg `-0.0195` n `8`; equity avg `-0.0084` n `169`; fx avg `0.0008` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0043` n `21`; unknown avg `18.5808` n `1247`
- 1h: commodity avg `-0.0045` n `13`; crypto_alt avg `-0.0308` n `240`; crypto_major avg `-0.0012` n `8`; equity avg `0.0057` n `169`; fx avg `0.0001` n `6`; index avg `-0.0` n `27`; metal avg `0.0073` n `21`; unknown avg `18.7114` n `1229`
- 4h: commodity avg `0.0914` n `13`; crypto_alt avg `-0.2982` n `240`; crypto_major avg `0.1951` n `8`; equity avg `0.0568` n `169`; fx avg `-0.0032` n `6`; index avg `0.0052` n `27`; metal avg `-0.0099` n `21`; unknown avg `19.1726` n `1213`
- 24h: commodity avg `-0.3801` n `13`; crypto_alt avg `-0.2352` n `240`; crypto_major avg `0.9048` n `8`; equity avg `0.1093` n `169`; fx avg `-0.1118` n `6`; index avg `0.0792` n `27`; metal avg `-0.1078` n `21`; unknown avg `3.4813` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
