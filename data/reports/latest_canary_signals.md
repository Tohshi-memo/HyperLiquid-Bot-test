# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T04:07:38.939449+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.5725` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.5212` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.1782` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `0.0137` n `240`; crypto_major avg `0.1384` n `8`; equity avg `0.0341` n `169`; fx avg `-0.0006` n `6`; index avg `0.0008` n `27`; metal avg `0.0051` n `21`; unknown avg `6.6002` n `1239`
- 1h: commodity avg `0.0274` n `13`; crypto_alt avg `0.071` n `240`; crypto_major avg `0.4841` n `8`; equity avg `0.1462` n `169`; fx avg `0.0075` n `6`; index avg `0.0171` n `27`; metal avg `0.0059` n `21`; unknown avg `2.5864` n `1245`
- 4h: commodity avg `0.061` n `13`; crypto_alt avg `0.427` n `240`; crypto_major avg `2.5822` n `8`; equity avg `0.404` n `169`; fx avg `0.0281` n `6`; index avg `0.0893` n `27`; metal avg `0.0097` n `21`; unknown avg `9.2077` n `1245`
- 24h: commodity avg `0.1187` n `13`; crypto_alt avg `0.7673` n `240`; crypto_major avg `1.3904` n `8`; equity avg `0.0994` n `169`; fx avg `0.0372` n `6`; index avg `-0.0732` n `27`; metal avg `-0.0509` n `21`; unknown avg `250.4344` n `1046`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
