# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T18:37:33.265155+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `0.0032` n `240`; crypto_major avg `-0.005` n `8`; equity avg `-0.0014` n `198`; fx avg `0.0` n `6`; index avg `0.0022` n `27`; metal avg `0.0121` n `21`; unknown avg `-0.1053` n `1372`
- 1h: commodity avg `-0.1098` n `13`; crypto_alt avg `0.1583` n `240`; crypto_major avg `0.341` n `8`; equity avg `0.0369` n `198`; fx avg `-0.0009` n `6`; index avg `0.0049` n `27`; metal avg `0.004` n `21`; unknown avg `2.9966` n `1356`
- 4h: commodity avg `-0.1232` n `13`; crypto_alt avg `-0.2403` n `240`; crypto_major avg `-0.0427` n `8`; equity avg `-0.0169` n `198`; fx avg `0.0076` n `6`; index avg `-0.0026` n `27`; metal avg `0.0439` n `21`; unknown avg `7.764` n `1346`
- 24h: commodity avg `-0.011` n `13`; crypto_alt avg `0.1668` n `240`; crypto_major avg `1.1469` n `8`; equity avg `-0.0481` n `198`; fx avg `-0.0551` n `6`; index avg `-0.0407` n `27`; metal avg `0.101` n `21`; unknown avg `3.364` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
