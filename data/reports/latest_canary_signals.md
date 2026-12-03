# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T16:52:30.317266+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `6.1607` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `5.9151` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.03` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.9765` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0708` n `13`; crypto_alt avg `-0.3826` n `240`; crypto_major avg `-0.2387` n `8`; equity avg `0.1829` n `169`; fx avg `0.0001` n `6`; index avg `0.0112` n `27`; metal avg `-0.0153` n `21`; unknown avg `0.2192` n `1267`
- 1h: commodity avg `0.3277` n `13`; crypto_alt avg `-0.9299` n `240`; crypto_major avg `-0.0175` n `8`; equity avg `0.991` n `169`; fx avg `-0.0051` n `6`; index avg `0.1067` n `27`; metal avg `-0.0164` n `21`; unknown avg `160.8401` n `1241`
- 4h: commodity avg `0.1932` n `13`; crypto_alt avg `3.8995` n `240`; crypto_major avg `6.1083` n `8`; equity avg `4.1318` n `169`; fx avg `0.0054` n `6`; index avg `0.3412` n `27`; metal avg `-0.0524` n `21`; unknown avg `10.9301` n `1238`
- 24h: commodity avg `-0.0825` n `13`; crypto_alt avg `-3.0315` n `240`; crypto_major avg `-4.808` n `8`; equity avg `3.3142` n `169`; fx avg `-0.16` n `6`; index avg `0.2703` n `27`; metal avg `0.5993` n `21`; unknown avg `264.5599` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
