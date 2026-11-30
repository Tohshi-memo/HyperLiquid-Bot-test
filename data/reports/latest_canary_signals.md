# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T14:07:30.066499+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0571` n `13`; crypto_alt avg `-0.3926` n `239`; crypto_major avg `-0.4558` n `8`; equity avg `-0.2844` n `168`; fx avg `-0.0224` n `6`; index avg `-0.0073` n `27`; metal avg `-0.1004` n `21`; unknown avg `39.9676` n `1253`
- 1h: commodity avg `-0.0621` n `13`; crypto_alt avg `-0.7663` n `239`; crypto_major avg `-0.8979` n `8`; equity avg `-0.7793` n `168`; fx avg `-0.0712` n `6`; index avg `-0.0547` n `27`; metal avg `-0.2116` n `21`; unknown avg `13.623` n `1259`
- 4h: commodity avg `-0.2071` n `13`; crypto_alt avg `-0.4793` n `239`; crypto_major avg `-0.9602` n `8`; equity avg `-0.5726` n `168`; fx avg `-0.0892` n `6`; index avg `-0.0165` n `27`; metal avg `-0.243` n `21`; unknown avg `56.6484` n `1205`
- 24h: commodity avg `0.0495` n `13`; crypto_alt avg `-0.5354` n `239`; crypto_major avg `-0.6145` n `8`; equity avg `0.3288` n `168`; fx avg `-0.2201` n `6`; index avg `0.1557` n `27`; metal avg `-0.3905` n `20`; unknown avg `12.3733` n `1021`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
