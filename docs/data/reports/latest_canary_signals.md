# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T19:07:51.045447+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.0474` n `240`; crypto_major avg `0.0809` n `8`; equity avg `0.0085` n `170`; fx avg `0.0009` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0007` n `21`; unknown avg `3.3637` n `1270`
- 1h: commodity avg `0.0092` n `13`; crypto_alt avg `0.0517` n `240`; crypto_major avg `0.4014` n `8`; equity avg `-0.0264` n `170`; fx avg `0.0067` n `6`; index avg `-0.0052` n `27`; metal avg `0.0095` n `21`; unknown avg `1.7539` n `1262`
- 4h: commodity avg `0.0094` n `13`; crypto_alt avg `-0.6287` n `240`; crypto_major avg `-0.7922` n `8`; equity avg `-0.216` n `170`; fx avg `0.0132` n `6`; index avg `-0.0218` n `27`; metal avg `-0.0168` n `21`; unknown avg `0.8661` n `1212`
- 24h: commodity avg `-0.0768` n `13`; crypto_alt avg `1.3658` n `240`; crypto_major avg `2.1615` n `8`; equity avg `0.7725` n `170`; fx avg `0.0467` n `6`; index avg `-0.0068` n `27`; metal avg `0.0387` n `21`; unknown avg `27.1865` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
