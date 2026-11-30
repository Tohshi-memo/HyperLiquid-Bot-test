# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T23:07:27.674118+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2915` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.2209` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5346` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `0.503` n `239`; crypto_major avg `0.5382` n `8`; equity avg `0.6195` n `168`; fx avg `0.0058` n `6`; index avg `0.0851` n `27`; metal avg `0.0977` n `21`; unknown avg `2.0533` n `1253`
- 1h: commodity avg `-0.007` n `13`; crypto_alt avg `0.7685` n `239`; crypto_major avg `0.9639` n `8`; equity avg `0.5256` n `168`; fx avg `0.0177` n `6`; index avg `0.0711` n `27`; metal avg `0.1027` n `21`; unknown avg `1.7528` n `1261`
- 4h: commodity avg `-0.0424` n `13`; crypto_alt avg `1.6569` n `239`; crypto_major avg `2.2491` n `8`; equity avg `0.7145` n `168`; fx avg `-0.0013` n `6`; index avg `0.0483` n `27`; metal avg `0.0282` n `21`; unknown avg `60.5145` n `1203`
- 24h: commodity avg `-0.2671` n `13`; crypto_alt avg `2.9536` n `239`; crypto_major avg `2.7885` n `8`; equity avg `3.5996` n `168`; fx avg `-0.2541` n `6`; index avg `0.3937` n `27`; metal avg `-0.3324` n `21`; unknown avg `295.2217` n `1045`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0436`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0434`, n `668`, weak_sample_signal
