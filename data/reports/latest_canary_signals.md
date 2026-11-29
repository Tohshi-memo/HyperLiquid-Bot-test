# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T21:52:37.330241+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3631` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.3164` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `0.05` n `239`; crypto_major avg `0.0812` n `8`; equity avg `0.1163` n `168`; fx avg `0.0013` n `6`; index avg `0.0117` n `27`; metal avg `-0.0088` n `21`; unknown avg `0.6423` n `1265`
- 1h: commodity avg `-0.0292` n `13`; crypto_alt avg `-1.2141` n `239`; crypto_major avg `-1.3665` n `8`; equity avg `-0.6259` n `168`; fx avg `0.0165` n `6`; index avg `-0.0501` n `27`; metal avg `-0.1242` n `21`; unknown avg `2.8038` n `1219`
- 4h: commodity avg `-0.0093` n `13`; crypto_alt avg `-1.246` n `239`; crypto_major avg `-1.4054` n `8`; equity avg `-0.4314` n `168`; fx avg `-0.0038` n `6`; index avg `-0.0423` n `27`; metal avg `-0.0876` n `20`; unknown avg `83.7397` n `1199`
- 24h: commodity avg `-0.1439` n `13`; crypto_alt avg `-0.1707` n `239`; crypto_major avg `0.3979` n `8`; equity avg `1.3219` n `168`; fx avg `0.0204` n `6`; index avg `0.1584` n `27`; metal avg `-0.0446` n `20`; unknown avg `167.9089` n `1030`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1549`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
