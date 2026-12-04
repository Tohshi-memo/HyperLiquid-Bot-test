# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T18:52:38.421194+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.5474` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.3672` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.3613` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `2.2831` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0659` n `13`; crypto_alt avg `-0.4552` n `240`; crypto_major avg `-0.2325` n `8`; equity avg `0.0154` n `169`; fx avg `0.0048` n `6`; index avg `0.0005` n `27`; metal avg `0.0315` n `21`; unknown avg `-0.0937` n `1259`
- 1h: commodity avg `0.1319` n `13`; crypto_alt avg `-0.5832` n `240`; crypto_major avg `-0.5691` n `8`; equity avg `-0.1084` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0206` n `27`; metal avg `0.0116` n `21`; unknown avg `3.6961` n `1239`
- 4h: commodity avg `0.0518` n `13`; crypto_alt avg `-2.3032` n `240`; crypto_major avg `-2.3154` n `8`; equity avg `0.0459` n `169`; fx avg `0.008` n `6`; index avg `-0.0323` n `27`; metal avg `0.232` n `21`; unknown avg `11.752` n `1229`
- 24h: commodity avg `-0.8589` n `13`; crypto_alt avg `-3.8444` n `240`; crypto_major avg `-3.8954` n `8`; equity avg `-3.0709` n `169`; fx avg `0.0056` n `6`; index avg `-0.3999` n `27`; metal avg `0.0542` n `21`; unknown avg `20.6373` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
