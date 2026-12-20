# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T06:22:31.417941+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `0.2344` n `240`; crypto_major avg `0.2483` n `8`; equity avg `0.0453` n `170`; fx avg `-0.0043` n `6`; index avg `0.0016` n `27`; metal avg `0.0085` n `21`; unknown avg `0.1846` n `1290`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.5506` n `240`; crypto_major avg `0.6352` n `8`; equity avg `0.0968` n `170`; fx avg `-0.0002` n `6`; index avg `0.0055` n `27`; metal avg `0.0169` n `21`; unknown avg `0.6861` n `1246`
- 4h: commodity avg `-0.0071` n `13`; crypto_alt avg `0.3031` n `240`; crypto_major avg `0.0239` n `8`; equity avg `-0.0085` n `170`; fx avg `-0.0314` n `6`; index avg `0.0011` n `27`; metal avg `-0.0049` n `21`; unknown avg `-0.058` n `1226`
- 24h: commodity avg `0.032` n `13`; crypto_alt avg `-0.3866` n `240`; crypto_major avg `-0.348` n `8`; equity avg `-0.2716` n `170`; fx avg `-0.0308` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0233` n `21`; unknown avg `4.975` n `922`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
