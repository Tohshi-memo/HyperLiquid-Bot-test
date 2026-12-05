# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T12:37:23.590525+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-4.4832` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-4.4469` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.4355` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-3.5681` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-2.8853` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `2.8619` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-2.8573` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.7` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `-2.2921` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0041` n `13`; crypto_alt avg `-0.4535` n `240`; crypto_major avg `-0.4157` n `8`; equity avg `-0.239` n `169`; fx avg `-0.0018` n `6`; index avg `-0.023` n `27`; metal avg `-0.0083` n `21`; unknown avg `157.5959` n `1271`
- 1h: commodity avg `-0.0319` n `13`; crypto_alt avg `-2.1271` n `240`; crypto_major avg `-2.9172` n `8`; equity avg `-0.6251` n `169`; fx avg `-0.0076` n `6`; index avg `-0.0553` n `27`; metal avg `-0.0599` n `21`; unknown avg `180.2732` n `1243`
- 4h: commodity avg `-0.0253` n `13`; crypto_alt avg `-3.6498` n `240`; crypto_major avg `-4.5085` n `8`; equity avg `-0.9404` n `169`; fx avg `-0.0119` n `6`; index avg `-0.073` n `27`; metal avg `-0.0616` n `21`; unknown avg `178.5286` n `1203`
- 24h: commodity avg `-0.1986` n `13`; crypto_alt avg `-13.6027` n `240`; crypto_major avg `-14.2805` n `8`; equity avg `-2.5691` n `169`; fx avg `-0.0009` n `6`; index avg `-0.2519` n `27`; metal avg `0.8724` n `21`; unknown avg `191.4269` n `1069`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
