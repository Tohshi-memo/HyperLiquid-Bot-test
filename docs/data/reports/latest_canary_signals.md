# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T08:22:32.236528+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0056` n `13`; crypto_alt avg `-0.04` n `240`; crypto_major avg `0.0235` n `8`; equity avg `0.0005` n `206`; fx avg `0.0008` n `6`; index avg `0.0016` n `27`; metal avg `0.0008` n `21`; unknown avg `0.3763` n `1373`
- 1h: commodity avg `0.0037` n `13`; crypto_alt avg `-0.0213` n `240`; crypto_major avg `0.1262` n `8`; equity avg `0.0096` n `206`; fx avg `0.0003` n `6`; index avg `0.0008` n `27`; metal avg `0.0088` n `21`; unknown avg `-0.0731` n `1309`
- 4h: commodity avg `0.0003` n `13`; crypto_alt avg `0.3687` n `240`; crypto_major avg `0.3745` n `8`; equity avg `0.093` n `206`; fx avg `0.0191` n `6`; index avg `0.0113` n `27`; metal avg `0.0294` n `21`; unknown avg `1.8085` n `1285`
- 24h: commodity avg `-0.0876` n `13`; crypto_alt avg `-0.0817` n `240`; crypto_major avg `0.4929` n `8`; equity avg `0.4987` n `203`; fx avg `-0.0266` n `6`; index avg `0.0095` n `27`; metal avg `0.0626` n `21`; unknown avg `156.0031` n `1045`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
