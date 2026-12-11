# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T13:07:37.057000+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1531` n `13`; crypto_alt avg `0.1277` n `240`; crypto_major avg `-0.0241` n `8`; equity avg `-0.0823` n `169`; fx avg `0.0071` n `6`; index avg `-0.0175` n `27`; metal avg `0.0094` n `21`; unknown avg `0.2382` n `1259`
- 1h: commodity avg `0.3588` n `13`; crypto_alt avg `0.1536` n `240`; crypto_major avg `-0.3754` n `8`; equity avg `-0.398` n `169`; fx avg `0.0219` n `6`; index avg `-0.0545` n `27`; metal avg `-0.1267` n `21`; unknown avg `0.239` n `1253`
- 4h: commodity avg `0.0127` n `13`; crypto_alt avg `1.4091` n `240`; crypto_major avg `0.5026` n `8`; equity avg `1.9297` n `169`; fx avg `-0.0051` n `6`; index avg `0.1903` n `27`; metal avg `0.2129` n `21`; unknown avg `18.482` n `1244`
- 24h: commodity avg `-0.7833` n `13`; crypto_alt avg `-1.5467` n `240`; crypto_major avg `-3.2167` n `8`; equity avg `-2.6979` n `169`; fx avg `-0.0694` n `6`; index avg `-0.4376` n `27`; metal avg `-0.745` n `21`; unknown avg `1.286` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
