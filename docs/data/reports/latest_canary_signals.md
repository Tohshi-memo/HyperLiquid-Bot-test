# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T19:52:34.417428+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.1527` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1322` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6731` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0214` n `13`; crypto_alt avg `-0.2822` n `240`; crypto_major avg `-0.1954` n `8`; equity avg `-0.0111` n `169`; fx avg `0.0` n `6`; index avg `0.0006` n `27`; metal avg `-0.0063` n `21`; unknown avg `157.8961` n `1271`
- 1h: commodity avg `-0.0274` n `13`; crypto_alt avg `-0.5505` n `240`; crypto_major avg `-0.781` n `8`; equity avg `-0.267` n `169`; fx avg `-0.0008` n `6`; index avg `-0.0368` n `27`; metal avg `0.0076` n `21`; unknown avg `63.0569` n `1253`
- 4h: commodity avg `-0.0101` n `13`; crypto_alt avg `2.1076` n `240`; crypto_major avg `2.1426` n `8`; equity avg `0.4695` n `169`; fx avg `-0.0002` n `6`; index avg `0.0433` n `27`; metal avg `0.0104` n `21`; unknown avg `199.2816` n `1199`
- 24h: commodity avg `-0.1741` n `13`; crypto_alt avg `-9.9729` n `240`; crypto_major avg `-10.6694` n `8`; equity avg `-1.9317` n `169`; fx avg `-0.0096` n `6`; index avg `-0.175` n `27`; metal avg `-0.149` n `21`; unknown avg `242.4403` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
