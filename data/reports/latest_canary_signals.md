# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T08:07:26.209665+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0023` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.1472` n `240`; crypto_major avg `-0.149` n `8`; equity avg `-0.1204` n `169`; fx avg `0.0102` n `6`; index avg `-0.0279` n `27`; metal avg `-0.0629` n `21`; unknown avg `0.1043` n `1226`
- 1h: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.1185` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `0.0722` n `169`; fx avg `0.0188` n `6`; index avg `0.0069` n `27`; metal avg `0.0106` n `21`; unknown avg `0.0622` n `1226`
- 4h: commodity avg `0.1435` n `13`; crypto_alt avg `-0.5922` n `240`; crypto_major avg `-0.9186` n `8`; equity avg `0.487` n `169`; fx avg `0.0305` n `6`; index avg `0.0837` n `27`; metal avg `0.1779` n `21`; unknown avg `0.2667` n `1193`
- 24h: commodity avg `-0.2524` n `13`; crypto_alt avg `-5.0582` n `240`; crypto_major avg `-5.4266` n `8`; equity avg `-1.7041` n `169`; fx avg `0.1103` n `6`; index avg `-0.2229` n `27`; metal avg `-0.0805` n `21`; unknown avg `259.8531` n `969`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1549`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
