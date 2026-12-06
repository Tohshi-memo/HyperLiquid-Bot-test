# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T04:37:29.941977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.1304` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0753` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.8324` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.2741` n `240`; crypto_major avg `-0.2529` n `8`; equity avg `-0.119` n `169`; fx avg `0.0054` n `6`; index avg `-0.0074` n `27`; metal avg `0.0023` n `21`; unknown avg `0.0536` n `1271`
- 1h: commodity avg `0.013` n `13`; crypto_alt avg `-0.6858` n `240`; crypto_major avg `-0.5802` n `8`; equity avg `-0.1005` n `169`; fx avg `0.0013` n `6`; index avg `-0.0` n `27`; metal avg `-0.0` n `21`; unknown avg `10.6983` n `1245`
- 4h: commodity avg `0.0572` n `13`; crypto_alt avg `0.1314` n `240`; crypto_major avg `2.1325` n `8`; equity avg `0.3001` n `169`; fx avg `0.0238` n `6`; index avg `0.0499` n `27`; metal avg `0.0021` n `21`; unknown avg `5.7822` n `1235`
- 24h: commodity avg `0.1141` n `13`; crypto_alt avg `-0.0173` n `240`; crypto_major avg `0.6932` n `8`; equity avg `0.0627` n `169`; fx avg `0.0596` n `6`; index avg `-0.0616` n `27`; metal avg `-0.0377` n `21`; unknown avg `253.4171` n `1038`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
