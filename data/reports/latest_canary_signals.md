# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T23:52:30.154233+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.8641` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.5611` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.7926` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0172` n `13`; crypto_alt avg `0.186` n `240`; crypto_major avg `0.0753` n `8`; equity avg `0.1031` n `169`; fx avg `-0.0313` n `6`; index avg `-0.0012` n `27`; metal avg `0.0673` n `21`; unknown avg `0.3788` n `1267`
- 1h: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.6471` n `240`; crypto_major avg `-0.8118` n `8`; equity avg `-0.1163` n `169`; fx avg `-0.0215` n `6`; index avg `-0.0364` n `27`; metal avg `-0.0676` n `21`; unknown avg `19.4149` n `1255`
- 4h: commodity avg `0.0437` n `13`; crypto_alt avg `1.8948` n `240`; crypto_major avg `2.6048` n `8`; equity avg `0.8122` n `169`; fx avg `-0.0296` n `6`; index avg `0.059` n `27`; metal avg `-0.2593` n `21`; unknown avg `27.1891` n `1221`
- 24h: commodity avg `-0.4159` n `13`; crypto_alt avg `-1.7747` n `240`; crypto_major avg `-3.5712` n `8`; equity avg `3.7434` n `169`; fx avg `-0.1942` n `6`; index avg `0.3404` n `27`; metal avg `0.5194` n `21`; unknown avg `337.2194` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
