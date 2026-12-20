# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T10:22:28.756198+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.004` n `13`; crypto_alt avg `-0.0919` n `240`; crypto_major avg `-0.1375` n `8`; equity avg `-0.0081` n `170`; fx avg `-0.003` n `6`; index avg `-0.0052` n `27`; metal avg `0.0` n `21`; unknown avg `0.3537` n `1287`
- 1h: commodity avg `-0.0107` n `13`; crypto_alt avg `-0.3228` n `240`; crypto_major avg `-0.1036` n `8`; equity avg `-0.1586` n `170`; fx avg `-0.0185` n `6`; index avg `-0.016` n `27`; metal avg `0.0069` n `21`; unknown avg `-0.062` n `1269`
- 4h: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.5335` n `240`; crypto_major avg `-0.1898` n `8`; equity avg `-0.3154` n `170`; fx avg `-0.0041` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0044` n `21`; unknown avg `-0.3581` n `1226`
- 24h: commodity avg `0.0243` n `13`; crypto_alt avg `-1.192` n `240`; crypto_major avg `-0.7129` n `8`; equity avg `-0.5264` n `170`; fx avg `-0.0151` n `6`; index avg `-0.0444` n `27`; metal avg `-0.0389` n `21`; unknown avg `-0.2473` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
