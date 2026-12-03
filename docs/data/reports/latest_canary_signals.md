# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T13:22:45.648662+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.7746` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.306` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1038` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.3182` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0696` n `13`; crypto_alt avg `0.4557` n `240`; crypto_major avg `0.3753` n `8`; equity avg `-0.0495` n `168`; fx avg `-0.0202` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0182` n `21`; unknown avg `158.5807` n `1265`
- 1h: commodity avg `-0.0753` n `13`; crypto_alt avg `1.0756` n `240`; crypto_major avg `0.3162` n `8`; equity avg `0.3863` n `168`; fx avg `-0.03` n `6`; index avg `0.0453` n `27`; metal avg `0.055` n `21`; unknown avg `0.2635` n `1255`
- 4h: commodity avg `-0.2703` n `13`; crypto_alt avg `-1.2851` n `240`; crypto_major avg `-3.3741` n `8`; equity avg `-1.0559` n `168`; fx avg `-0.0261` n `6`; index avg `-0.0681` n `27`; metal avg `0.4005` n `21`; unknown avg `404.3954` n `1113`
- 24h: commodity avg `-0.5744` n `13`; crypto_alt avg `-5.223` n `240`; crypto_major avg `-9.2038` n `8`; equity avg `0.6506` n `168`; fx avg `-0.2733` n `6`; index avg `0.01` n `27`; metal avg `0.884` n `21`; unknown avg `216.7963` n `999`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
