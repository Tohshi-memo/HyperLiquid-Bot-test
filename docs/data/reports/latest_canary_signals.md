# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T23:07:32.225747+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2968` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0434` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.5281` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.341` n `240`; crypto_major avg `-0.351` n `8`; equity avg `-0.0865` n `169`; fx avg `0.0218` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0511` n `21`; unknown avg `19.1811` n `1247`
- 1h: commodity avg `-0.0042` n `13`; crypto_alt avg `0.0845` n `240`; crypto_major avg `-0.1385` n `8`; equity avg `0.128` n `169`; fx avg `0.019` n `6`; index avg `0.0148` n `27`; metal avg `-0.05` n `21`; unknown avg `19.2122` n `1255`
- 4h: commodity avg `-0.0085` n `13`; crypto_alt avg `1.3042` n `240`; crypto_major avg `2.0349` n `8`; equity avg `0.5068` n `169`; fx avg `-0.0006` n `6`; index avg `0.069` n `27`; metal avg `-0.2619` n `21`; unknown avg `29.3711` n `1221`
- 24h: commodity avg `-0.4365` n `13`; crypto_alt avg `-2.0473` n `240`; crypto_major avg `-3.7637` n `8`; equity avg `3.3762` n `169`; fx avg `-0.1618` n `6`; index avg `0.3283` n `27`; metal avg `0.3821` n `21`; unknown avg `197.0017` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.054`, n `668`, weak_sample_signal
