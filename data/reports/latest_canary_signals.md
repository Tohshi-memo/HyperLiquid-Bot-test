# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T06:37:28.092501+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.1253` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.5639` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.4634` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3667` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0133` n `13`; crypto_alt avg `0.5318` n `240`; crypto_major avg `0.4059` n `8`; equity avg `0.2284` n `168`; fx avg `0.0176` n `6`; index avg `0.0088` n `27`; metal avg `0.0834` n `21`; unknown avg `59.9722` n `1265`
- 1h: commodity avg `0.0557` n `13`; crypto_alt avg `-0.4326` n `240`; crypto_major avg `-0.2949` n `8`; equity avg `0.2737` n `168`; fx avg `0.032` n `6`; index avg `0.003` n `27`; metal avg `0.1893` n `21`; unknown avg `-0.0083` n `1225`
- 4h: commodity avg `-0.0447` n `13`; crypto_alt avg `-1.7623` n `240`; crypto_major avg `-2.4114` n `8`; equity avg `0.7139` n `168`; fx avg `0.0134` n `6`; index avg `0.052` n `27`; metal avg `0.1525` n `21`; unknown avg `3.8676` n `1197`
- 24h: commodity avg `-0.2404` n `13`; crypto_alt avg `-1.8746` n `240`; crypto_major avg `-3.9303` n `8`; equity avg `2.8368` n `168`; fx avg `-0.1731` n `6`; index avg `0.2667` n `27`; metal avg `1.0057` n `21`; unknown avg `236.2463` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0472`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.047`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0453`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0427`, n `668`, weak_sample_signal
