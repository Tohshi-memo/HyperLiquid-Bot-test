# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T19:37:27.314701+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.461` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-3.0709` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.0684` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.0622` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.3942` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0817` n `13`; crypto_alt avg `-0.4378` n `240`; crypto_major avg `-0.5416` n `8`; equity avg `-0.1346` n `169`; fx avg `-0.0126` n `6`; index avg `-0.011` n `27`; metal avg `-0.0082` n `21`; unknown avg `1.2355` n `1267`
- 1h: commodity avg `-0.1798` n `13`; crypto_alt avg `-1.0915` n `240`; crypto_major avg `-1.4001` n `8`; equity avg `-0.1516` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0059` n `27`; metal avg `0.0341` n `21`; unknown avg `1.3194` n `1259`
- 4h: commodity avg `0.0586` n `13`; crypto_alt avg `-3.3659` n `240`; crypto_major avg `-3.0036` n `8`; equity avg `0.4574` n `169`; fx avg `-0.0194` n `6`; index avg `0.0648` n `27`; metal avg `0.0673` n `21`; unknown avg `131.4697` n `1223`
- 24h: commodity avg `-0.5117` n `13`; crypto_alt avg `-5.0019` n `240`; crypto_major avg `-8.2148` n `8`; equity avg `1.6321` n `169`; fx avg `-0.1734` n `6`; index avg `0.1671` n `27`; metal avg `0.5433` n `21`; unknown avg `1.1854` n `996`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0481`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0459`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0428`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0427`, n `668`, weak_sample_signal
