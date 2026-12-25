# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T15:16:29.306553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6194` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5555` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0062` n `13`; crypto_alt avg `-0.0551` n `240`; crypto_major avg `-0.0678` n `8`; equity avg `0.0034` n `198`; fx avg `0.0008` n `6`; index avg `0.001` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.2743` n `1374`
- 1h: commodity avg `0.0073` n `13`; crypto_alt avg `-0.7221` n `240`; crypto_major avg `-0.8188` n `8`; equity avg `-0.1589` n `198`; fx avg `0.0044` n `6`; index avg `-0.0168` n `27`; metal avg `0.0119` n `21`; unknown avg `0.3528` n `1352`
- 4h: commodity avg `0.2244` n `13`; crypto_alt avg `-1.5171` n `240`; crypto_major avg `-1.5926` n `8`; equity avg `-0.3036` n `198`; fx avg `-0.0219` n `6`; index avg `-0.0371` n `27`; metal avg `0.0268` n `21`; unknown avg `4.2963` n `1338`
- 24h: commodity avg `0.042` n `13`; crypto_alt avg `-1.0321` n `240`; crypto_major avg `-0.7797` n `8`; equity avg `-0.666` n `198`; fx avg `-0.0827` n `6`; index avg `-0.121` n `27`; metal avg `-0.0472` n `21`; unknown avg `3.4532` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
