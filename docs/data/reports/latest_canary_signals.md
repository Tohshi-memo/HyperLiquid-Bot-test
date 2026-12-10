# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T18:22:32.717788+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0851` n `13`; crypto_alt avg `0.0921` n `240`; crypto_major avg `0.2105` n `8`; equity avg `-0.1891` n `169`; fx avg `-0.0304` n `6`; index avg `-0.0204` n `27`; metal avg `0.0075` n `21`; unknown avg `0.1463` n `1274`
- 1h: commodity avg `-0.1099` n `13`; crypto_alt avg `0.0873` n `240`; crypto_major avg `0.0918` n `8`; equity avg `-0.8643` n `169`; fx avg `-0.0342` n `6`; index avg `-0.084` n `27`; metal avg `-0.0924` n `21`; unknown avg `2.4257` n `1260`
- 4h: commodity avg `-0.1454` n `13`; crypto_alt avg `-0.6335` n `240`; crypto_major avg `-1.0834` n `8`; equity avg `-1.911` n `169`; fx avg `-0.0265` n `6`; index avg `-0.2392` n `27`; metal avg `-0.4958` n `21`; unknown avg `0.5611` n `1248`
- 24h: commodity avg `0.0869` n `13`; crypto_alt avg `-0.532` n `240`; crypto_major avg `-2.7484` n `8`; equity avg `-2.4719` n `169`; fx avg `-0.109` n `6`; index avg `-0.3367` n `27`; metal avg `-0.6215` n `21`; unknown avg `76.5299` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
