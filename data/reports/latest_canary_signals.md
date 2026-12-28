# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T13:52:31.808122+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.03` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0418` n `13`; crypto_alt avg `-0.2074` n `240`; crypto_major avg `-0.3458` n `8`; equity avg `-0.1591` n `206`; fx avg `-0.0108` n `6`; index avg `-0.027` n `27`; metal avg `-0.0149` n `21`; unknown avg `0.5575` n `1376`
- 1h: commodity avg `0.1079` n `13`; crypto_alt avg `0.0361` n `240`; crypto_major avg `0.3365` n `8`; equity avg `0.1853` n `206`; fx avg `-0.0083` n `6`; index avg `0.0021` n `27`; metal avg `-0.0532` n `21`; unknown avg `1.2398` n `1346`
- 4h: commodity avg `-0.0271` n `13`; crypto_alt avg `0.2164` n `240`; crypto_major avg `0.3883` n `8`; equity avg `0.2252` n `206`; fx avg `-0.029` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0996` n `21`; unknown avg `249.2108` n `1270`
- 24h: commodity avg `-0.3251` n `13`; crypto_alt avg `-2.8975` n `240`; crypto_major avg `-1.7714` n `8`; equity avg `-1.9871` n `206`; fx avg `0.1001` n `6`; index avg `-0.1397` n `27`; metal avg `-0.4654` n `21`; unknown avg `316.5552` n `997`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
