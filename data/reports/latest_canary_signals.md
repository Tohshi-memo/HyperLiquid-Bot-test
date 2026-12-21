# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T19:52:30.170158+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0059` n `13`; crypto_alt avg `0.0236` n `240`; crypto_major avg `0.1506` n `8`; equity avg `0.0479` n `188`; fx avg `0.0034` n `6`; index avg `0.0042` n `27`; metal avg `-0.002` n `21`; unknown avg `1.5542` n `1294`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.2354` n `240`; crypto_major avg `-0.0686` n `8`; equity avg `-0.0933` n `188`; fx avg `0.0035` n `6`; index avg `0.0105` n `27`; metal avg `-0.0112` n `21`; unknown avg `0.4005` n `1270`
- 4h: commodity avg `0.0519` n `13`; crypto_alt avg `-0.3027` n `240`; crypto_major avg `-0.6657` n `8`; equity avg `0.0627` n `188`; fx avg `-0.0197` n `6`; index avg `0.0059` n `27`; metal avg `-0.021` n `21`; unknown avg `0.4941` n `1258`
- 24h: commodity avg `0.149` n `13`; crypto_alt avg `-3.9825` n `240`; crypto_major avg `-3.6843` n `8`; equity avg `-0.1404` n `187`; fx avg `-0.1266` n `6`; index avg `0.0` n `27`; metal avg `-0.2205` n `21`; unknown avg `-1.3475` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
