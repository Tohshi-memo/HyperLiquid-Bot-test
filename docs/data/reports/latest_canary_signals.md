# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T21:22:26.496434+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `2.5767` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.4553` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `2.0257` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.02` n `13`; crypto_alt avg `1.9815` n `240`; crypto_major avg `2.272` n `8`; equity avg `0.4995` n `169`; fx avg `0.0044` n `6`; index avg `0.0415` n `27`; metal avg `-0.0263` n `21`; unknown avg `21.3649` n `1265`
- 1h: commodity avg `0.0313` n `13`; crypto_alt avg `2.3294` n `240`; crypto_major avg `2.4866` n `8`; equity avg `0.4609` n `169`; fx avg `-0.0004` n `6`; index avg `0.0508` n `27`; metal avg `-0.0901` n `21`; unknown avg `169.6781` n `1237`
- 4h: commodity avg `-0.1387` n `13`; crypto_alt avg `0.7595` n `240`; crypto_major avg `0.7994` n `8`; equity avg `-0.0286` n `169`; fx avg `-0.0191` n `6`; index avg `0.0449` n `27`; metal avg `-0.0777` n `21`; unknown avg `139.3699` n `1217`
- 24h: commodity avg `-0.4331` n `13`; crypto_alt avg `-1.7887` n `240`; crypto_major avg `-4.068` n `8`; equity avg `3.164` n `169`; fx avg `-0.1773` n `6`; index avg `0.3177` n `27`; metal avg `0.4234` n `21`; unknown avg `165.2375` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0549`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0479`, n `668`, weak_sample_signal
