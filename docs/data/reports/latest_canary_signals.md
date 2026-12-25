# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T02:52:35.301526+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0089` n `13`; crypto_alt avg `-0.0923` n `240`; crypto_major avg `-0.2745` n `8`; equity avg `-0.0638` n `198`; fx avg `0.0017` n `6`; index avg `0.0018` n `27`; metal avg `-0.0028` n `21`; unknown avg `1.3599` n `1366`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `-0.062` n `240`; crypto_major avg `-0.2151` n `8`; equity avg `-0.1536` n `198`; fx avg `-0.0074` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0044` n `21`; unknown avg `0.5329` n `1348`
- 4h: commodity avg `-0.0418` n `13`; crypto_alt avg `0.117` n `240`; crypto_major avg `0.2846` n `8`; equity avg `-0.0799` n `198`; fx avg `-0.0177` n `6`; index avg `0.0001` n `27`; metal avg `-0.005` n `21`; unknown avg `1.7653` n `1330`
- 24h: commodity avg `-0.4971` n `13`; crypto_alt avg `2.1155` n `240`; crypto_major avg `2.5802` n `8`; equity avg `0.5329` n `197`; fx avg `0.0457` n `6`; index avg `-0.0018` n `27`; metal avg `0.1313` n `21`; unknown avg `0.6763` n `1092`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
