# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T22:37:31.187098+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `0.1034` n `240`; crypto_major avg `0.1621` n `8`; equity avg `0.0362` n `188`; fx avg `-0.0039` n `6`; index avg `-0.0009` n `27`; metal avg `0.0065` n `21`; unknown avg `-0.0541` n `1294`
- 1h: commodity avg `-0.0051` n `13`; crypto_alt avg `0.2604` n `240`; crypto_major avg `0.7245` n `8`; equity avg `-0.1129` n `188`; fx avg `-0.0077` n `6`; index avg `-0.0094` n `27`; metal avg `0.0457` n `21`; unknown avg `245.1005` n `1274`
- 4h: commodity avg `0.1216` n `13`; crypto_alt avg `0.2315` n `240`; crypto_major avg `0.3864` n `8`; equity avg `0.0002` n `188`; fx avg `-0.0052` n `6`; index avg `0.037` n `27`; metal avg `0.0319` n `21`; unknown avg `0.691` n `1094`
- 24h: commodity avg `0.3251` n `13`; crypto_alt avg `-1.6404` n `240`; crypto_major avg `-1.4198` n `8`; equity avg `0.3835` n `187`; fx avg `-0.0929` n `6`; index avg `0.0504` n `27`; metal avg `-0.1893` n `21`; unknown avg `-0.2238` n `834`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
