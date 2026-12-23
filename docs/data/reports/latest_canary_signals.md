# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T06:37:40.252948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0346` n `13`; crypto_alt avg `-0.0791` n `240`; crypto_major avg `-0.0782` n `8`; equity avg `-0.0265` n `188`; fx avg `-0.0026` n `6`; index avg `-0.0065` n `27`; metal avg `0.004` n `21`; unknown avg `0.1252` n `1370`
- 1h: commodity avg `-0.0172` n `13`; crypto_alt avg `0.0654` n `240`; crypto_major avg `0.1547` n `8`; equity avg `-0.002` n `188`; fx avg `-0.0224` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0469` n `21`; unknown avg `-0.2607` n `1328`
- 4h: commodity avg `-0.0746` n `13`; crypto_alt avg `0.1947` n `240`; crypto_major avg `0.224` n `8`; equity avg `-0.0685` n `188`; fx avg `-0.037` n `6`; index avg `-0.0138` n `27`; metal avg `-0.3103` n `21`; unknown avg `0.0944` n `1314`
- 24h: commodity avg `0.4311` n `13`; crypto_alt avg `2.0523` n `240`; crypto_major avg `3.4604` n `8`; equity avg `-1.4752` n `188`; fx avg `-0.0301` n `6`; index avg `-0.097` n `27`; metal avg `-0.1958` n `21`; unknown avg `4.169` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
