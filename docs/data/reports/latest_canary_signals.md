# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T19:37:27.755996+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.72` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.9834` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.9482` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.6348` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.0092` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.8475` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.6396` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0292` n `13`; crypto_alt avg `-0.4728` n `240`; crypto_major avg `-0.4544` n `8`; equity avg `0.2002` n `169`; fx avg `0.0166` n `6`; index avg `0.0201` n `27`; metal avg `0.0819` n `21`; unknown avg `0.7525` n `1272`
- 1h: commodity avg `-0.066` n `13`; crypto_alt avg `-1.4834` n `240`; crypto_major avg `-1.9316` n `8`; equity avg `-0.5808` n `169`; fx avg `-0.055` n `6`; index avg `-0.0841` n `27`; metal avg `-0.292` n `21`; unknown avg `1.7041` n `1258`
- 4h: commodity avg `-0.079` n `13`; crypto_alt avg `-2.5091` n `240`; crypto_major avg `-3.0624` n `8`; equity avg `-1.0532` n `169`; fx avg `-0.0634` n `6`; index avg `-0.1142` n `27`; metal avg `-0.4276` n `21`; unknown avg `9.2596` n `1250`
- 24h: commodity avg `-0.3365` n `13`; crypto_alt avg `-1.2773` n `240`; crypto_major avg `1.3474` n `8`; equity avg `1.1023` n `169`; fx avg `0.0595` n `6`; index avg `0.0221` n `27`; metal avg `-0.1304` n `21`; unknown avg `1.1118` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
