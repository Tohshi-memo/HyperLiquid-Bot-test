# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T19:52:28.707834+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `-0.1636` n `240`; crypto_major avg `-0.1477` n `8`; equity avg `0.0196` n `170`; fx avg `-0.0013` n `6`; index avg `0.0039` n `27`; metal avg `0.0032` n `21`; unknown avg `0.0727` n `1290`
- 1h: commodity avg `-0.002` n `13`; crypto_alt avg `0.0786` n `240`; crypto_major avg `0.2809` n `8`; equity avg `0.0839` n `170`; fx avg `-0.0025` n `6`; index avg `0.0085` n `27`; metal avg `0.0029` n `21`; unknown avg `5.6051` n `1270`
- 4h: commodity avg `0.0042` n `13`; crypto_alt avg `-0.727` n `240`; crypto_major avg `-0.5856` n `8`; equity avg `-0.1411` n `170`; fx avg `0.0024` n `6`; index avg `-0.0107` n `27`; metal avg `-0.015` n `21`; unknown avg `0.2373` n `1218`
- 24h: commodity avg `-0.0935` n `13`; crypto_alt avg `1.5322` n `240`; crypto_major avg `2.7592` n `8`; equity avg `0.9359` n `170`; fx avg `0.0263` n `6`; index avg `0.0015` n `27`; metal avg `0.0623` n `21`; unknown avg `29.2553` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
