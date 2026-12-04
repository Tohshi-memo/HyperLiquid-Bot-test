# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T21:22:32.448767+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6818` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.6546` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.6227` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6711` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.4103` n `240`; crypto_major avg `-0.4665` n `8`; equity avg `0.1703` n `169`; fx avg `-0.0068` n `6`; index avg `0.0187` n `27`; metal avg `0.0123` n `21`; unknown avg `-0.1677` n `1222`
- 1h: commodity avg `0.0036` n `13`; crypto_alt avg `0.3045` n `240`; crypto_major avg `0.1396` n `8`; equity avg `-0.0008` n `169`; fx avg `-0.0132` n `6`; index avg `0.0191` n `27`; metal avg `0.0106` n `21`; unknown avg `-0.4756` n `1176`
- 4h: commodity avg `-0.0464` n `13`; crypto_alt avg `-1.9506` n `240`; crypto_major avg `-2.701` n `8`; equity avg `-1.0299` n `169`; fx avg `-0.0239` n `6`; index avg `-0.0783` n `27`; metal avg `-0.0192` n `21`; unknown avg `215.8612` n `1151`
- 24h: commodity avg `-0.8688` n `13`; crypto_alt avg `-6.5186` n `240`; crypto_major avg `-7.6158` n `8`; equity avg `-4.1913` n `169`; fx avg `0.0098` n `6`; index avg `-0.4955` n `27`; metal avg `0.2181` n `21`; unknown avg `23.372` n `1025`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
