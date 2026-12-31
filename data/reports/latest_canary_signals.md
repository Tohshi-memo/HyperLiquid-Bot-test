# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T12:07:32.707902+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.16` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0838` n `13`; crypto_alt avg `-0.1486` n `240`; crypto_major avg `-0.1293` n `8`; equity avg `-0.1123` n `209`; fx avg `0.004` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0677` n `21`; unknown avg `0.721` n `1467`
- 1h: commodity avg `-0.0848` n `13`; crypto_alt avg `0.1204` n `240`; crypto_major avg `0.2383` n `8`; equity avg `-0.2333` n `209`; fx avg `0.0072` n `6`; index avg `-0.0223` n `27`; metal avg `0.0041` n `21`; unknown avg `0.5279` n `1467`
- 4h: commodity avg `0.3186` n `13`; crypto_alt avg `-0.0637` n `240`; crypto_major avg `0.2532` n `8`; equity avg `-0.0413` n `209`; fx avg `0.1017` n `6`; index avg `-0.0` n `27`; metal avg `-0.0362` n `21`; unknown avg `4.5275` n `1445`
- 24h: commodity avg `0.8121` n `13`; crypto_alt avg `1.6074` n `240`; crypto_major avg `3.0851` n `8`; equity avg `-1.6834` n `209`; fx avg `-0.0545` n `6`; index avg `-0.2145` n `27`; metal avg `1.0546` n `21`; unknown avg `16.618` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
