# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T10:52:33.055540+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0129` n `13`; crypto_alt avg `0.0457` n `240`; crypto_major avg `0.2473` n `8`; equity avg `-0.003` n `209`; fx avg `-0.0082` n `6`; index avg `-0.0042` n `27`; metal avg `-0.023` n `21`; unknown avg `1.5468` n `1505`
- 1h: commodity avg `0.1362` n `13`; crypto_alt avg `-0.1355` n `240`; crypto_major avg `0.1492` n `8`; equity avg `-0.0391` n `209`; fx avg `-0.021` n `6`; index avg `-0.005` n `27`; metal avg `-0.2074` n `21`; unknown avg `1.2716` n `1485`
- 4h: commodity avg `0.4273` n `13`; crypto_alt avg `-0.2285` n `240`; crypto_major avg `-0.2937` n `8`; equity avg `-0.1499` n `209`; fx avg `0.1015` n `6`; index avg `-0.0224` n `27`; metal avg `-0.261` n `21`; unknown avg `2.2193` n `1414`
- 24h: commodity avg `0.9745` n `13`; crypto_alt avg `1.745` n `240`; crypto_major avg `2.8573` n `8`; equity avg `-1.2525` n `209`; fx avg `-0.0302` n `6`; index avg `-0.1786` n `27`; metal avg `0.8655` n `21`; unknown avg `16.0934` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1388`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
