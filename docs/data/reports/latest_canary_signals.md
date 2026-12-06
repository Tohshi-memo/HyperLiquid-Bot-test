# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T04:52:30.892784+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.3636` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.3145` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.104` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.1648` n `240`; crypto_major avg `0.0485` n `8`; equity avg `-0.0105` n `169`; fx avg `-0.0013` n `6`; index avg `0.0008` n `27`; metal avg `0.0075` n `21`; unknown avg `-0.097` n `1269`
- 1h: commodity avg `0.0123` n `13`; crypto_alt avg `-0.4015` n `240`; crypto_major avg `0.1215` n `8`; equity avg `-0.0576` n `169`; fx avg `-0.0026` n `6`; index avg `0.0004` n `27`; metal avg `0.0088` n `21`; unknown avg `11.0147` n `1241`
- 4h: commodity avg `0.0642` n `13`; crypto_alt avg `0.286` n `240`; crypto_major avg `2.3787` n `8`; equity avg `0.2747` n `169`; fx avg `0.0188` n `6`; index avg `0.0544` n `27`; metal avg `0.0151` n `21`; unknown avg `6.167` n `1237`
- 24h: commodity avg `0.1415` n `13`; crypto_alt avg `-0.3509` n `240`; crypto_major avg `0.6342` n `8`; equity avg `0.0213` n `169`; fx avg `0.0627` n `6`; index avg `-0.0614` n `27`; metal avg `-0.0259` n `21`; unknown avg `252.9637` n `1040`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
