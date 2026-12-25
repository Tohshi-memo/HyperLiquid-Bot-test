# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T01:37:36.711367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `0.0293` n `240`; crypto_major avg `-0.0159` n `8`; equity avg `0.0469` n `198`; fx avg `0.0055` n `6`; index avg `0.0052` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.4709` n `1366`
- 1h: commodity avg `-0.0054` n `13`; crypto_alt avg `0.0087` n `240`; crypto_major avg `0.1846` n `8`; equity avg `0.1017` n `198`; fx avg `-0.0069` n `6`; index avg `0.0132` n `27`; metal avg `0.0025` n `21`; unknown avg `-0.2288` n `1346`
- 4h: commodity avg `-0.0133` n `13`; crypto_alt avg `0.8443` n `240`; crypto_major avg `1.3357` n `8`; equity avg `0.3342` n `198`; fx avg `-0.0005` n `6`; index avg `0.0146` n `27`; metal avg `0.013` n `21`; unknown avg `6.5072` n `1324`
- 24h: commodity avg `-0.5571` n `13`; crypto_alt avg `1.9815` n `240`; crypto_major avg `2.6926` n `8`; equity avg `0.7853` n `197`; fx avg `0.0719` n `6`; index avg `0.0119` n `27`; metal avg `0.3343` n `21`; unknown avg `1.0711` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
