# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T13:37:30.515963+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.13` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.895` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.8525` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.9437` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0862` n `13`; crypto_alt avg `0.3439` n `240`; crypto_major avg `0.4476` n `8`; equity avg `-0.0914` n `169`; fx avg `0.0085` n `6`; index avg `-0.0098` n `27`; metal avg `0.1086` n `21`; unknown avg `1.1474` n `1270`
- 1h: commodity avg `0.0919` n `13`; crypto_alt avg `1.0826` n `240`; crypto_major avg `1.4758` n `8`; equity avg `0.3833` n `169`; fx avg `0.0078` n `6`; index avg `0.0211` n `27`; metal avg `0.1363` n `21`; unknown avg `0.4456` n `1256`
- 4h: commodity avg `0.097` n `13`; crypto_alt avg `1.4755` n `240`; crypto_major avg `2.992` n `8`; equity avg `1.0483` n `169`; fx avg `0.0552` n `6`; index avg `0.0712` n `27`; metal avg `0.1395` n `21`; unknown avg `22.41` n `1242`
- 24h: commodity avg `-0.4344` n `13`; crypto_alt avg `-0.0987` n `240`; crypto_major avg `3.4817` n `8`; equity avg `-0.4543` n `169`; fx avg `0.2057` n `6`; index avg `-0.0231` n `27`; metal avg `0.173` n `21`; unknown avg `84.3674` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1458`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
