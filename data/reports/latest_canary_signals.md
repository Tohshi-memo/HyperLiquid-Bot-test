# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T10:22:26.392911+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.4199` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.0952` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.0613` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.5287` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.7214` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.3804` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0511` n `13`; crypto_alt avg `0.1843` n `240`; crypto_major avg `0.0858` n `8`; equity avg `0.3038` n `168`; fx avg `0.0247` n `6`; index avg `0.0463` n `27`; metal avg `0.0855` n `21`; unknown avg `0.2148` n `1237`
- 1h: commodity avg `-0.0594` n `13`; crypto_alt avg `-1.3984` n `240`; crypto_major avg `-1.3651` n `8`; equity avg `-0.1829` n `168`; fx avg `0.0088` n `6`; index avg `0.0153` n `27`; metal avg `0.3563` n `21`; unknown avg `0.5267` n `1139`
- 4h: commodity avg `-0.1227` n `13`; crypto_alt avg `-2.372` n `240`; crypto_major avg `-3.184` n `8`; equity avg `-0.6553` n `168`; fx avg `-0.0094` n `6`; index avg `-0.0888` n `27`; metal avg `0.2359` n `21`; unknown avg `0.7608` n `1095`
- 24h: commodity avg `-0.5503` n `13`; crypto_alt avg `-4.7805` n `240`; crypto_major avg `-6.98` n `8`; equity avg `2.4233` n `168`; fx avg `-0.2702` n `6`; index avg `0.1831` n `27`; metal avg `1.1233` n `21`; unknown avg `237.2725` n `955`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
