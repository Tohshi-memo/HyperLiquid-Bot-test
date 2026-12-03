# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T22:22:29.220608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.1768` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.1191` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.4186` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.15` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `0.7122` n `240`; crypto_major avg `0.7273` n `8`; equity avg `0.2272` n `169`; fx avg `0.0141` n `6`; index avg `0.0252` n `27`; metal avg `0.0063` n `21`; unknown avg `-0.0463` n `1265`
- 1h: commodity avg `-0.0194` n `13`; crypto_alt avg `0.0649` n `240`; crypto_major avg `0.4616` n `8`; equity avg `0.064` n `169`; fx avg `0.0161` n `6`; index avg `0.0011` n `27`; metal avg `0.0019` n `21`; unknown avg `181.7731` n `1249`
- 4h: commodity avg `-0.1166` n `13`; crypto_alt avg `3.2195` n `240`; crypto_major avg `4.0602` n `8`; equity avg `0.6416` n `169`; fx avg `0.0042` n `6`; index avg `0.0805` n `27`; metal avg `-0.0589` n `21`; unknown avg `172.6266` n `1219`
- 24h: commodity avg `-0.4553` n `13`; crypto_alt avg `-1.7844` n `240`; crypto_major avg `-3.332` n `8`; equity avg `3.2091` n `169`; fx avg `-0.1678` n `6`; index avg `0.308` n `27`; metal avg `0.4071` n `21`; unknown avg `158.6725` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0624`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
