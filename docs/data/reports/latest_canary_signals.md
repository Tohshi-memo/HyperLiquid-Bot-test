# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T20:07:44.706871+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.7099` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.6318` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.5918` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.8709` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2412` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0542` n `13`; crypto_alt avg `-0.3803` n `240`; crypto_major avg `-0.2353` n `8`; equity avg `0.1307` n `169`; fx avg `-0.0045` n `6`; index avg `0.0195` n `27`; metal avg `-0.0723` n `21`; unknown avg `25.1363` n `1233`
- 1h: commodity avg `-0.0097` n `13`; crypto_alt avg `-1.253` n `240`; crypto_major avg `-1.2405` n `8`; equity avg `-0.2013` n `169`; fx avg `-0.0187` n `6`; index avg `0.0007` n `27`; metal avg `-0.0913` n `21`; unknown avg `29.7972` n `1239`
- 4h: commodity avg `0.0287` n `13`; crypto_alt avg `-3.6493` n `240`; crypto_major avg `-3.6812` n `8`; equity avg `-0.8103` n `169`; fx avg `-0.0519` n `6`; index avg `-0.0494` n `27`; metal avg `-0.0894` n `21`; unknown avg `3.476` n `1229`
- 24h: commodity avg `-0.4281` n `13`; crypto_alt avg `-4.8093` n `240`; crypto_major avg `-7.8936` n `8`; equity avg `1.4555` n `169`; fx avg `-0.1727` n `6`; index avg `0.162` n `27`; metal avg `0.4667` n `21`; unknown avg `1.9302` n `996`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0465`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0431`, n `668`, weak_sample_signal
