# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T10:52:27.713694+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1258` n `13`; crypto_alt avg `0.4014` n `240`; crypto_major avg `0.3636` n `8`; equity avg `0.2722` n `169`; fx avg `-0.0168` n `6`; index avg `0.0289` n `27`; metal avg `0.0523` n `21`; unknown avg `0.5601` n `1273`
- 1h: commodity avg `-0.2731` n `13`; crypto_alt avg `0.6297` n `240`; crypto_major avg `0.2937` n `8`; equity avg `0.989` n `169`; fx avg `-0.0022` n `6`; index avg `0.1186` n `27`; metal avg `0.1072` n `21`; unknown avg `1.4386` n `1263`
- 4h: commodity avg `-0.3575` n `13`; crypto_alt avg `0.8496` n `240`; crypto_major avg `0.2435` n `8`; equity avg `1.5394` n `169`; fx avg `0.0768` n `6`; index avg `0.1714` n `27`; metal avg `0.5038` n `21`; unknown avg `188.7967` n `1068`
- 24h: commodity avg `-0.603` n `13`; crypto_alt avg `-1.0593` n `240`; crypto_major avg `-1.7445` n `8`; equity avg `-2.3273` n `169`; fx avg `-0.1144` n `6`; index avg `-0.3992` n `27`; metal avg `-0.5229` n `21`; unknown avg `-0.093` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1441`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
