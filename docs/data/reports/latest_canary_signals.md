# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T11:07:28.228159+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.7962` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.555` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.5425` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.6722` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0292` n `13`; crypto_alt avg `-0.3327` n `240`; crypto_major avg `-0.4687` n `8`; equity avg `-0.304` n `168`; fx avg `0.0075` n `6`; index avg `-0.0264` n `27`; metal avg `-0.0561` n `21`; unknown avg `160.5708` n `1247`
- 1h: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.3051` n `240`; crypto_major avg `-1.0199` n `8`; equity avg `-0.0786` n `168`; fx avg `0.0191` n `6`; index avg `-0.0401` n `27`; metal avg `0.0692` n `21`; unknown avg `41.6387` n `1205`
- 4h: commodity avg `-0.144` n `13`; crypto_alt avg `-2.6372` n `240`; crypto_major avg `-3.699` n `8`; equity avg `-1.0268` n `168`; fx avg `-0.0391` n `6`; index avg `-0.1565` n `27`; metal avg `0.0972` n `21`; unknown avg `110.2533` n `1087`
- 24h: commodity avg `-0.5762` n `13`; crypto_alt avg `-5.355` n `240`; crypto_major avg `-8.0997` n `8`; equity avg `1.8838` n `168`; fx avg `-0.2725` n `6`; index avg `0.081` n `27`; metal avg `1.0313` n `21`; unknown avg `164.6474` n `995`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0527`, n `668`, weak_sample_signal
