# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T16:22:39.150048+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `5.5098` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `5.4543` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.9437` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1415` n `13`; crypto_alt avg `-0.6546` n `240`; crypto_major avg `-0.153` n `8`; equity avg `-0.2996` n `169`; fx avg `-0.0225` n `6`; index avg `-0.0321` n `27`; metal avg `-0.0685` n `21`; unknown avg `-0.1201` n `1257`
- 1h: commodity avg `0.1902` n `13`; crypto_alt avg `-0.2067` n `240`; crypto_major avg `0.6539` n `8`; equity avg `1.1398` n `169`; fx avg `0.0051` n `6`; index avg `0.1041` n `27`; metal avg `-0.0325` n `21`; unknown avg `160.8132` n `1241`
- 4h: commodity avg `0.1186` n `13`; crypto_alt avg `4.2851` n `240`; crypto_major avg `5.5729` n `8`; equity avg `3.6292` n `169`; fx avg `0.0018` n `6`; index avg `0.302` n `27`; metal avg `0.0631` n `21`; unknown avg `177.473` n `1238`
- 24h: commodity avg `-0.2785` n `13`; crypto_alt avg `-1.8867` n `240`; crypto_major avg `-4.0597` n `8`; equity avg `3.4149` n `169`; fx avg `-0.1575` n `6`; index avg `0.2855` n `27`; metal avg `0.6866` n `21`; unknown avg `265.5056` n `1000`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
