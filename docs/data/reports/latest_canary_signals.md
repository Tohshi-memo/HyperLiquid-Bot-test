# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T15:22:41.200260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.6495` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.4656` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.0705` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.9326` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.05` n `13`; crypto_alt avg `1.1143` n `240`; crypto_major avg `1.7615` n `8`; equity avg `0.4639` n `168`; fx avg `0.026` n `6`; index avg `0.0227` n `27`; metal avg `0.0541` n `21`; unknown avg `165.1759` n `1264`
- 1h: commodity avg `0.0764` n `13`; crypto_alt avg `1.2902` n `240`; crypto_major avg `2.063` n `8`; equity avg `1.3909` n `168`; fx avg `0.0276` n `6`; index avg `0.1115` n `27`; metal avg `0.1304` n `21`; unknown avg `166.5449` n `1252`
- 4h: commodity avg `-0.1453` n `13`; crypto_alt avg `4.0233` n `240`; crypto_major avg `3.5042` n `8`; equity avg `1.4337` n `168`; fx avg `-0.0175` n `6`; index avg `0.1391` n `27`; metal avg `0.0386` n `21`; unknown avg `9.071` n `1235`
- 24h: commodity avg `-0.6904` n `13`; crypto_alt avg `-1.7776` n `240`; crypto_major avg `-4.6216` n `8`; equity avg `2.3219` n `168`; fx avg `-0.2077` n `6`; index avg `0.1707` n `27`; metal avg `0.6941` n `21`; unknown avg `463.0468` n `1005`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0477`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
