# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T09:37:24.802483+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3442` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.0739` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `0.3012` n `240`; crypto_major avg `0.3568` n `8`; equity avg `0.1112` n `169`; fx avg `-0.0012` n `6`; index avg `0.0178` n `27`; metal avg `0.0151` n `21`; unknown avg `1.0529` n `1271`
- 1h: commodity avg `-0.0041` n `13`; crypto_alt avg `-0.9248` n `240`; crypto_major avg `-1.3692` n `8`; equity avg `-0.3005` n `169`; fx avg `-0.0024` n `6`; index avg `-0.025` n `27`; metal avg `-0.0061` n `21`; unknown avg `-0.1068` n `1253`
- 4h: commodity avg `0.026` n `13`; crypto_alt avg `-1.0723` n `240`; crypto_major avg `-1.0739` n `8`; equity avg `-0.1014` n `169`; fx avg `0.0004` n `6`; index avg `0.0` n `27`; metal avg `-0.0199` n `21`; unknown avg `2.6814` n `1196`
- 24h: commodity avg `-0.3947` n `13`; crypto_alt avg `-10.6671` n `240`; crypto_major avg `-10.3469` n `8`; equity avg `-1.2837` n `169`; fx avg `-0.018` n `6`; index avg `-0.1206` n `27`; metal avg `1.0361` n `21`; unknown avg `1.9958` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
