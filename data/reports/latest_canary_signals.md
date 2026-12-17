# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T14:37:46.947856+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0098` n `13`; crypto_alt avg `0.0559` n `240`; crypto_major avg `0.0884` n `8`; equity avg `0.778` n `170`; fx avg `0.0094` n `6`; index avg `0.0539` n `27`; metal avg `0.0002` n `21`; unknown avg `-0.0293` n `1280`
- 1h: commodity avg `-0.0669` n `13`; crypto_alt avg `-0.0768` n `240`; crypto_major avg `-0.1739` n `8`; equity avg `1.0027` n `170`; fx avg `-0.0605` n `6`; index avg `0.0817` n `27`; metal avg `-0.1126` n `21`; unknown avg `0.461` n `1262`
- 4h: commodity avg `-0.1006` n `13`; crypto_alt avg `0.1063` n `240`; crypto_major avg `-0.1123` n `8`; equity avg `0.8197` n `170`; fx avg `-0.1363` n `6`; index avg `0.0242` n `27`; metal avg `0.0679` n `21`; unknown avg `0.0667` n `1246`
- 24h: commodity avg `0.432` n `13`; crypto_alt avg `3.7672` n `240`; crypto_major avg `4.3668` n `8`; equity avg `4.4012` n `170`; fx avg `-0.2151` n `6`; index avg `0.388` n `27`; metal avg `0.7234` n `21`; unknown avg `3.2936` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0524`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0481`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
