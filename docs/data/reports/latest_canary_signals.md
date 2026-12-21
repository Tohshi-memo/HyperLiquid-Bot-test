# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T22:52:33.044978+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `0.0963` n `240`; crypto_major avg `0.1131` n `8`; equity avg `0.0221` n `188`; fx avg `0.0025` n `6`; index avg `-0.0001` n `27`; metal avg `0.0008` n `21`; unknown avg `0.031` n `1292`
- 1h: commodity avg `0.0068` n `13`; crypto_alt avg `0.2753` n `240`; crypto_major avg `0.5104` n `8`; equity avg `-0.0327` n `188`; fx avg `-0.0074` n `6`; index avg `-0.0079` n `27`; metal avg `0.0151` n `21`; unknown avg `-0.1052` n `1272`
- 4h: commodity avg `0.1478` n `13`; crypto_alt avg `0.3186` n `240`; crypto_major avg `0.5923` n `8`; equity avg `0.0553` n `188`; fx avg `-0.0062` n `6`; index avg `0.0308` n `27`; metal avg `0.0088` n `21`; unknown avg `0.5216` n `1094`
- 24h: commodity avg `0.3455` n `13`; crypto_alt avg `-1.6285` n `240`; crypto_major avg `-1.2297` n `8`; equity avg `0.4038` n `187`; fx avg `-0.0959` n `6`; index avg `0.0585` n `27`; metal avg `-0.181` n `21`; unknown avg `0.3453` n `836`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
