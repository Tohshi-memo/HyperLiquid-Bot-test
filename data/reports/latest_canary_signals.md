# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T14:07:38.051793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7168` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.2665` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0291` n `13`; crypto_alt avg `0.2051` n `240`; crypto_major avg `0.1723` n `8`; equity avg `0.1276` n `169`; fx avg `0.0` n `6`; index avg `0.0102` n `27`; metal avg `0.0003` n `21`; unknown avg `159.9537` n `1251`
- 1h: commodity avg `-0.051` n `13`; crypto_alt avg `-0.2535` n `240`; crypto_major avg `-1.2536` n `8`; equity avg `0.026` n `169`; fx avg `0.0024` n `6`; index avg `0.0129` n `27`; metal avg `-0.0089` n `21`; unknown avg `174.2121` n `1253`
- 4h: commodity avg `0.0352` n `13`; crypto_alt avg `2.2301` n `240`; crypto_major avg `1.7281` n `8`; equity avg `0.4403` n `169`; fx avg `-0.0069` n `6`; index avg `0.079` n `27`; metal avg `0.0113` n `21`; unknown avg `161.5819` n `1239`
- 24h: commodity avg `0.1697` n `13`; crypto_alt avg `7.2191` n `240`; crypto_major avg `7.0441` n `8`; equity avg `1.2501` n `169`; fx avg `0.0724` n `6`; index avg `0.022` n `27`; metal avg `0.107` n `21`; unknown avg `70.6127` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1477`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
