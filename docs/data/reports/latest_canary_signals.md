# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T16:22:40.325993+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `-0.0048` n `240`; crypto_major avg `0.1078` n `8`; equity avg `0.1271` n `196`; fx avg `0.0105` n `6`; index avg `0.0124` n `27`; metal avg `0.0442` n `21`; unknown avg `0.1552` n `1366`
- 1h: commodity avg `0.1537` n `13`; crypto_alt avg `0.6216` n `240`; crypto_major avg `0.8959` n `8`; equity avg `0.5115` n `196`; fx avg `0.0171` n `6`; index avg `0.0318` n `27`; metal avg `0.1084` n `21`; unknown avg `1.6438` n `1336`
- 4h: commodity avg `-0.0491` n `13`; crypto_alt avg `-0.1821` n `240`; crypto_major avg `-0.8354` n `8`; equity avg `0.2579` n `196`; fx avg `-0.0074` n `6`; index avg `0.0147` n `27`; metal avg `-0.0938` n `21`; unknown avg `94.9943` n `1332`
- 24h: commodity avg `-0.7921` n `13`; crypto_alt avg `2.2727` n `240`; crypto_major avg `2.3392` n `8`; equity avg `0.9343` n `194`; fx avg `-0.0363` n `6`; index avg `0.1235` n `27`; metal avg `0.074` n `21`; unknown avg `3.2624` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1649`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
