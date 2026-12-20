# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T06:52:36.748601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0311` n `13`; crypto_alt avg `-0.1622` n `240`; crypto_major avg `-0.1006` n `8`; equity avg `-0.012` n `170`; fx avg `0.0016` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0017` n `21`; unknown avg `0.2306` n `1290`
- 1h: commodity avg `-0.0409` n `13`; crypto_alt avg `0.1978` n `240`; crypto_major avg `0.3503` n `8`; equity avg `0.0657` n `170`; fx avg `0.0016` n `6`; index avg `0.0001` n `27`; metal avg `0.0012` n `21`; unknown avg `0.1362` n `1242`
- 4h: commodity avg `-0.044` n `13`; crypto_alt avg `0.1365` n `240`; crypto_major avg `0.0186` n `8`; equity avg `0.0234` n `170`; fx avg `-0.0296` n `6`; index avg `0.0019` n `27`; metal avg `-0.0148` n `21`; unknown avg `0.0248` n `1228`
- 24h: commodity avg `0.0002` n `13`; crypto_alt avg `-0.6444` n `240`; crypto_major avg `-0.7163` n `8`; equity avg `-0.3145` n `170`; fx avg `-0.0285` n `6`; index avg `-0.022` n `27`; metal avg `-0.0368` n `21`; unknown avg `4.9906` n `922`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
