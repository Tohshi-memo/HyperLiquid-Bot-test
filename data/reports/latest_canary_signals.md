# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T03:37:42.561545+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.2365` n `240`; crypto_major avg `0.348` n `8`; equity avg `0.5255` n `169`; fx avg `-0.0143` n `6`; index avg `0.0657` n `27`; metal avg `0.1248` n `21`; unknown avg `2.8937` n `1268`
- 1h: commodity avg `-0.0246` n `13`; crypto_alt avg `-0.0309` n `240`; crypto_major avg `0.0195` n `8`; equity avg `0.7047` n `169`; fx avg `-0.0471` n `6`; index avg `0.083` n `27`; metal avg `0.1467` n `21`; unknown avg `4.6323` n `1254`
- 4h: commodity avg `-0.2924` n `13`; crypto_alt avg `-0.2309` n `240`; crypto_major avg `-0.2257` n `8`; equity avg `-0.1292` n `169`; fx avg `0.0404` n `6`; index avg `-0.0654` n `27`; metal avg `-0.2283` n `21`; unknown avg `4.8891` n `1236`
- 24h: commodity avg `-0.0715` n `13`; crypto_alt avg `-2.3205` n `240`; crypto_major avg `-3.2488` n `8`; equity avg `-3.9495` n `169`; fx avg `-0.1342` n `6`; index avg `-0.5032` n `27`; metal avg `-1.226` n `21`; unknown avg `580.0212` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1414`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
