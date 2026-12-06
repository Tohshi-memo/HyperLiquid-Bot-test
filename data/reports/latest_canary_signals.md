# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T22:07:43.006799+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0125` n `13`; crypto_alt avg `-0.218` n `240`; crypto_major avg `-0.4427` n `8`; equity avg `0.0107` n `169`; fx avg `-0.0193` n `6`; index avg `0.0118` n `27`; metal avg `0.0009` n `21`; unknown avg `1.0564` n `1241`
- 1h: commodity avg `0.0021` n `13`; crypto_alt avg `-0.397` n `240`; crypto_major avg `-0.3911` n `8`; equity avg `-0.0076` n `169`; fx avg `-0.0447` n `6`; index avg `0.0204` n `27`; metal avg `-0.0019` n `21`; unknown avg `1.4252` n `1245`
- 4h: commodity avg `-0.0135` n `13`; crypto_alt avg `-0.2465` n `240`; crypto_major avg `-0.2556` n `8`; equity avg `-0.2606` n `169`; fx avg `-0.0442` n `6`; index avg `-0.0276` n `27`; metal avg `-0.0249` n `21`; unknown avg `1.2535` n `1195`
- 24h: commodity avg `0.0843` n `13`; crypto_alt avg `3.8302` n `240`; crypto_major avg `5.3438` n `8`; equity avg `1.376` n `169`; fx avg `-0.047` n `6`; index avg `0.0997` n `27`; metal avg `0.1385` n `21`; unknown avg `77.2447` n `1061`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1503`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
