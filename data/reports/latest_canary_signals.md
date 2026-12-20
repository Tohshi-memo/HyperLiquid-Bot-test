# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T10:37:35.209671+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `0.1234` n `240`; crypto_major avg `0.1544` n `8`; equity avg `0.047` n `170`; fx avg `0.0085` n `6`; index avg `0.0089` n `27`; metal avg `0.0` n `21`; unknown avg `0.0243` n `1285`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `-0.2542` n `240`; crypto_major avg `-0.2254` n `8`; equity avg `-0.1454` n `170`; fx avg `-0.0096` n `6`; index avg `-0.0061` n `27`; metal avg `0.0053` n `21`; unknown avg `0.1682` n `1267`
- 4h: commodity avg `0.0015` n `13`; crypto_alt avg `-0.3774` n `240`; crypto_major avg `0.0112` n `8`; equity avg `-0.2683` n `170`; fx avg `0.0044` n `6`; index avg `-0.0088` n `27`; metal avg `0.0061` n `21`; unknown avg `0.4976` n `1224`
- 24h: commodity avg `0.0319` n `13`; crypto_alt avg `-1.1495` n `240`; crypto_major avg `-0.7384` n `8`; equity avg `-0.4955` n `170`; fx avg `-0.0066` n `6`; index avg `-0.0323` n `27`; metal avg `-0.0355` n `21`; unknown avg `-0.275` n `978`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
