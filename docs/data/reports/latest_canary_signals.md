# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T15:22:24.656364+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3461` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.345` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5083` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0085` n `13`; crypto_alt avg `0.4083` n `240`; crypto_major avg `0.6684` n `8`; equity avg `0.0187` n `169`; fx avg `0.0013` n `6`; index avg `0.0136` n `27`; metal avg `0.0094` n `21`; unknown avg `0.4629` n `1269`
- 1h: commodity avg `0.009` n `13`; crypto_alt avg `0.6503` n `240`; crypto_major avg `0.805` n `8`; equity avg `0.4263` n `169`; fx avg `-0.0052` n `6`; index avg `0.0613` n `27`; metal avg `0.0424` n `21`; unknown avg `129.2227` n `1257`
- 4h: commodity avg `0.0669` n `13`; crypto_alt avg `2.0812` n `240`; crypto_major avg `2.413` n `8`; equity avg `0.9047` n `169`; fx avg `0.0093` n `6`; index avg `0.1306` n `27`; metal avg `0.068` n `21`; unknown avg `160.9376` n `1247`
- 24h: commodity avg `0.1281` n `13`; crypto_alt avg `7.6519` n `240`; crypto_major avg `8.3964` n `8`; equity avg `1.9722` n `169`; fx avg `0.0437` n `6`; index avg `0.1148` n `27`; metal avg `0.1319` n `21`; unknown avg `115.0023` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1512`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
