# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T22:52:25.910231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3438` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0979` n `13`; crypto_alt avg `-0.1998` n `240`; crypto_major avg `-0.2805` n `8`; equity avg `-0.07` n `169`; fx avg `-0.0069` n `6`; index avg `-0.0203` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.1466` n `1261`
- 1h: commodity avg `-0.1225` n `13`; crypto_alt avg `-0.8061` n `240`; crypto_major avg `-1.3717` n `8`; equity avg `-0.2225` n `169`; fx avg `-0.0449` n `6`; index avg `-0.0279` n `27`; metal avg `-0.0165` n `21`; unknown avg `2.6307` n `1227`
- 4h: commodity avg `-0.1035` n `13`; crypto_alt avg `-0.5342` n `240`; crypto_major avg `-0.8018` n `8`; equity avg `-0.6721` n `169`; fx avg `-0.0624` n `6`; index avg `-0.0848` n `27`; metal avg `-0.021` n `21`; unknown avg `211.7327` n `1187`
- 24h: commodity avg `-0.0195` n `13`; crypto_alt avg `3.8513` n `240`; crypto_major avg `5.5922` n `8`; equity avg `1.2969` n `169`; fx avg `-0.0522` n `6`; index avg `0.072` n `27`; metal avg `0.1394` n `21`; unknown avg `78.961` n `1043`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1675`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1442`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
