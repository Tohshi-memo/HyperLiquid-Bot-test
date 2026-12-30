# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T05:07:34.696798+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0515` n `13`; crypto_alt avg `0.3837` n `240`; crypto_major avg `0.6234` n `8`; equity avg `0.2783` n `206`; fx avg `-0.0003` n `6`; index avg `0.0275` n `27`; metal avg `0.113` n `21`; unknown avg `1.6023` n `1478`
- 1h: commodity avg `-0.0152` n `13`; crypto_alt avg `1.1061` n `240`; crypto_major avg `0.9307` n `8`; equity avg `0.346` n `206`; fx avg `-0.0388` n `6`; index avg `0.0387` n `27`; metal avg `0.1543` n `21`; unknown avg `4.1433` n `1472`
- 4h: commodity avg `-0.0511` n `13`; crypto_alt avg `1.0944` n `240`; crypto_major avg `0.5823` n `8`; equity avg `0.2302` n `206`; fx avg `-0.0223` n `6`; index avg `0.0327` n `27`; metal avg `0.2048` n `21`; unknown avg `379.7441` n `1456`
- 24h: commodity avg `-0.6525` n `13`; crypto_alt avg `-0.054` n `240`; crypto_major avg `-1.9484` n `8`; equity avg `-1.3647` n `206`; fx avg `-0.093` n `6`; index avg `-0.0543` n `27`; metal avg `-0.4565` n `21`; unknown avg `4.6602` n `1082`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
