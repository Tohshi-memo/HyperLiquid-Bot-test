# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T09:22:26.660710+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `0.0147` n `240`; crypto_major avg `0.0179` n `8`; equity avg `0.0014` n `198`; fx avg `0.0005` n `6`; index avg `-0.0018` n `27`; metal avg `0.0036` n `21`; unknown avg `0.0563` n `1368`
- 1h: commodity avg `-0.0303` n `13`; crypto_alt avg `0.1433` n `240`; crypto_major avg `0.3833` n `8`; equity avg `-0.0132` n `198`; fx avg `0.0025` n `6`; index avg `-0.0116` n `27`; metal avg `0.0019` n `21`; unknown avg `-0.3824` n `1344`
- 4h: commodity avg `0.0074` n `13`; crypto_alt avg `0.5272` n `240`; crypto_major avg `0.5966` n `8`; equity avg `-0.0975` n `198`; fx avg `0.0175` n `6`; index avg `-0.0354` n `27`; metal avg `0.0062` n `21`; unknown avg `15.6419` n `1272`
- 24h: commodity avg `-0.2306` n `13`; crypto_alt avg `1.656` n `240`; crypto_major avg `1.8175` n `8`; equity avg `0.1947` n `198`; fx avg `0.073` n `6`; index avg `-0.0148` n `27`; metal avg `-0.1095` n `21`; unknown avg `-0.1156` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
