# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T15:22:35.436756+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.8015` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_metal_divergence: score `-1.7975` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6125` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.0259` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1257` n `13`; crypto_alt avg `-0.4082` n `240`; crypto_major avg `-0.4984` n `8`; equity avg `-0.2004` n `169`; fx avg `-0.0002` n `6`; index avg `-0.0083` n `27`; metal avg `0.0326` n `21`; unknown avg `0.255` n `1265`
- 1h: commodity avg `-0.0937` n `13`; crypto_alt avg `-1.3905` n `240`; crypto_major avg `-1.6868` n `8`; equity avg `-1.2396` n `169`; fx avg `0.0144` n `6`; index avg `-0.0743` n `27`; metal avg `0.1147` n `21`; unknown avg `-0.3389` n `1253`
- 4h: commodity avg `-0.3951` n `13`; crypto_alt avg `-1.0295` n `240`; crypto_major avg `-1.112` n `8`; equity avg `-1.4367` n `169`; fx avg `0.0293` n `6`; index avg `-0.0861` n `27`; metal avg `0.6855` n `21`; unknown avg `0.6609` n `1225`
- 24h: commodity avg `-0.8031` n `13`; crypto_alt avg `-4.311` n `240`; crypto_major avg `-4.0947` n `8`; equity avg `-3.2882` n `169`; fx avg `-0.0128` n `6`; index avg `-0.3541` n `27`; metal avg `-0.2544` n `21`; unknown avg `336.3628` n `1099`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
