# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T03:52:25.467189+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7294` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.693` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.3436` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `-0.4503` n `240`; crypto_major avg `-0.6528` n `8`; equity avg `-0.0535` n `169`; fx avg `0.0026` n `6`; index avg `0.0004` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.0659` n `1271`
- 1h: commodity avg `0.0262` n `13`; crypto_alt avg `0.1868` n `240`; crypto_major avg `0.7019` n `8`; equity avg `0.1802` n `169`; fx avg `0.0087` n `6`; index avg `0.028` n `27`; metal avg `0.015` n `21`; unknown avg `0.0142` n `1261`
- 4h: commodity avg `0.0684` n `13`; crypto_alt avg `0.7011` n `240`; crypto_major avg `2.7614` n `8`; equity avg `0.4178` n `169`; fx avg `0.0052` n `6`; index avg `0.0515` n `27`; metal avg `0.032` n `21`; unknown avg `1.3085` n `1237`
- 24h: commodity avg `0.0588` n `13`; crypto_alt avg `0.9275` n `240`; crypto_major avg `1.3268` n `8`; equity avg `0.0266` n `169`; fx avg `0.0182` n `6`; index avg `-0.0791` n `27`; metal avg `-0.0589` n `21`; unknown avg `251.2728` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
