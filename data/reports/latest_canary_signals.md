# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T16:37:33.985013+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.2361` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.1176` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1185` n `13`; crypto_alt avg `-0.524` n `240`; crypto_major avg `-0.641` n `8`; equity avg `-0.1169` n `169`; fx avg `-0.0044` n `6`; index avg `-0.0102` n `27`; metal avg `-0.025` n `21`; unknown avg `1.4289` n `1270`
- 1h: commodity avg `-0.2464` n `13`; crypto_alt avg `-0.8889` n `240`; crypto_major avg `-1.3095` n `8`; equity avg `-0.932` n `169`; fx avg `-0.0188` n `6`; index avg `-0.0734` n `27`; metal avg `-0.1054` n `21`; unknown avg `1.2267` n `1240`
- 4h: commodity avg `-0.3574` n `13`; crypto_alt avg `-0.4325` n `240`; crypto_major avg `-1.2466` n `8`; equity avg `-1.4464` n `169`; fx avg `-0.0049` n `6`; index avg `-0.129` n `27`; metal avg `-0.1304` n `21`; unknown avg `1.2832` n `1242`
- 24h: commodity avg `-0.6004` n `13`; crypto_alt avg `-0.7369` n `240`; crypto_major avg `-1.5406` n `8`; equity avg `-3.7649` n `169`; fx avg `-0.0649` n `6`; index avg `-0.3315` n `27`; metal avg `-0.4725` n `21`; unknown avg `0.2276` n `1029`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
