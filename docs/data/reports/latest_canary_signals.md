# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T03:52:25.778416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.98` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0184` n `13`; crypto_alt avg `0.1732` n `240`; crypto_major avg `0.3069` n `8`; equity avg `0.0017` n `169`; fx avg `-0.0058` n `6`; index avg `-0.0026` n `27`; metal avg `0.0013` n `21`; unknown avg `0.278` n `1274`
- 1h: commodity avg `0.0471` n `13`; crypto_alt avg `-0.0474` n `240`; crypto_major avg `-0.0035` n `8`; equity avg `-0.1069` n `169`; fx avg `-0.0123` n `6`; index avg `0.0025` n `27`; metal avg `0.2042` n `21`; unknown avg `-0.1433` n `1260`
- 4h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.8393` n `240`; crypto_major avg `-0.5977` n `8`; equity avg `-0.4428` n `169`; fx avg `0.0086` n `6`; index avg `-0.0059` n `27`; metal avg `0.1867` n `21`; unknown avg `3.2167` n `1242`
- 24h: commodity avg `0.1767` n `13`; crypto_alt avg `-0.7918` n `240`; crypto_major avg `-0.33` n `8`; equity avg `-1.7689` n `169`; fx avg `0.0634` n `6`; index avg `-0.0519` n `27`; metal avg `-0.2868` n `21`; unknown avg `0.4499` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
