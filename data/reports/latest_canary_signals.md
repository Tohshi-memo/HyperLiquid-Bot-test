# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T15:22:35.516929+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0003` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0307` n `13`; crypto_alt avg `0.1736` n `240`; crypto_major avg `0.2524` n `8`; equity avg `0.0733` n `169`; fx avg `0.0287` n `6`; index avg `0.0089` n `27`; metal avg `-0.0425` n `21`; unknown avg `0.0894` n `1270`
- 1h: commodity avg `-0.0153` n `13`; crypto_alt avg `0.5257` n `240`; crypto_major avg `0.7301` n `8`; equity avg `-0.1532` n `169`; fx avg `0.0095` n `6`; index avg `-0.0134` n `27`; metal avg `0.0291` n `21`; unknown avg `407.8392` n `1258`
- 4h: commodity avg `-0.2276` n `13`; crypto_alt avg `-0.3918` n `240`; crypto_major avg `-1.0884` n `8`; equity avg `-1.1649` n `169`; fx avg `0.0001` n `6`; index avg `-0.0881` n `27`; metal avg `-0.1284` n `21`; unknown avg `361.6398` n `1246`
- 24h: commodity avg `-0.3463` n `13`; crypto_alt avg `0.4902` n `240`; crypto_major avg `0.1773` n `8`; equity avg `-2.8516` n `169`; fx avg `-0.0558` n `6`; index avg `-0.2046` n `27`; metal avg `-0.3046` n `21`; unknown avg `158.2837` n `1029`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
