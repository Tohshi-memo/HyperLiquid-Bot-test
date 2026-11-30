# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T12:07:26.416756+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `-0.1683` n `239`; crypto_major avg `-0.4915` n `8`; equity avg `-0.3758` n `168`; fx avg `0.0001` n `6`; index avg `-0.0344` n `27`; metal avg `-0.0755` n `21`; unknown avg `0.178` n `1247`
- 1h: commodity avg `-0.1068` n `13`; crypto_alt avg `-0.4` n `239`; crypto_major avg `-0.8628` n `8`; equity avg `-0.696` n `168`; fx avg `0.0019` n `6`; index avg `-0.0681` n `27`; metal avg `-0.1617` n `21`; unknown avg `80.6554` n `1253`
- 4h: commodity avg `-0.0835` n `13`; crypto_alt avg `-0.3543` n `239`; crypto_major avg `-1.0827` n `8`; equity avg `-0.7453` n `168`; fx avg `-0.0122` n `6`; index avg `-0.0917` n `27`; metal avg `-0.2431` n `21`; unknown avg `129.1527` n `1169`
- 24h: commodity avg `0.0231` n `13`; crypto_alt avg `1.3682` n `239`; crypto_major avg `1.1315` n `8`; equity avg `1.4433` n `168`; fx avg `-0.1274` n `6`; index avg `0.2299` n `27`; metal avg `-0.1563` n `20`; unknown avg `7.3665` n `1016`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1446`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1373`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
