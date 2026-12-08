# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T13:22:28.313913+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.216` n `240`; crypto_major avg `-0.1714` n `8`; equity avg `-0.1196` n `169`; fx avg `-0.0147` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0729` n `21`; unknown avg `0.0069` n `1268`
- 1h: commodity avg `0.1187` n `13`; crypto_alt avg `-0.4837` n `240`; crypto_major avg `-0.8848` n `8`; equity avg `-0.3652` n `169`; fx avg `-0.0043` n `6`; index avg `-0.0362` n `27`; metal avg `-0.0607` n `21`; unknown avg `42.4841` n `1258`
- 4h: commodity avg `0.1007` n `13`; crypto_alt avg `-0.3214` n `240`; crypto_major avg `-0.4266` n `8`; equity avg `-0.6387` n `169`; fx avg `-0.0252` n `6`; index avg `-0.0438` n `27`; metal avg `-0.278` n `21`; unknown avg `0.6181` n `1244`
- 24h: commodity avg `-0.3056` n `13`; crypto_alt avg `2.1293` n `240`; crypto_major avg `-0.0884` n `8`; equity avg `4.2354` n `169`; fx avg `0.0606` n `6`; index avg `0.1139` n `27`; metal avg `-0.1966` n `21`; unknown avg `14.1409` n `1138`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
