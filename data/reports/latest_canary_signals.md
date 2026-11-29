# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T23:22:26.457815+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.3093` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1417` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0751` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.051` n `13`; crypto_alt avg `0.3158` n `239`; crypto_major avg `0.2513` n `8`; equity avg `0.1331` n `168`; fx avg `0.0021` n `6`; index avg `0.0252` n `27`; metal avg `0.1818` n `21`; unknown avg `-0.1519` n `1253`
- 1h: commodity avg `-0.0493` n `13`; crypto_alt avg `-0.3979` n `239`; crypto_major avg `-0.3965` n `8`; equity avg `-0.0275` n `168`; fx avg `-0.025` n `6`; index avg `-0.0091` n `27`; metal avg `0.2322` n `21`; unknown avg `41.8633` n `1225`
- 4h: commodity avg `-0.13` n `13`; crypto_alt avg `-2.0444` n `239`; crypto_major avg `-2.2051` n `8`; equity avg `-0.8045` n `168`; fx avg `0.0133` n `6`; index avg `-0.0634` n `27`; metal avg `0.1042` n `21`; unknown avg `84.4895` n `1157`
- 24h: commodity avg `-0.1941` n `13`; crypto_alt avg `-1.0175` n `239`; crypto_major avg `-0.4931` n `8`; equity avg `0.9394` n `168`; fx avg `0.006` n `6`; index avg `0.1215` n `27`; metal avg `0.2012` n `20`; unknown avg `229.4167` n `994`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
