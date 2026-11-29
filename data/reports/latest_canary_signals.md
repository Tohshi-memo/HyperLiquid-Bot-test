# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T03:37:34.324050+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.007` n `13`; crypto_alt avg `-0.2797` n `239`; crypto_major avg `-0.1405` n `8`; equity avg `-0.0153` n `168`; fx avg `0.0` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0086` n `20`; unknown avg `0.0602` n `1264`
- 1h: commodity avg `-0.0196` n `13`; crypto_alt avg `0.0351` n `239`; crypto_major avg `0.0622` n `8`; equity avg `0.187` n `168`; fx avg `0.0093` n `6`; index avg `0.0178` n `27`; metal avg `0.0117` n `20`; unknown avg `1.5615` n `1260`
- 4h: commodity avg `-0.0903` n `13`; crypto_alt avg `-0.6133` n `239`; crypto_major avg `-0.4385` n `8`; equity avg `0.2823` n `168`; fx avg `0.0045` n `6`; index avg `0.0326` n `27`; metal avg `-0.0084` n `20`; unknown avg `162.1395` n `1246`
- 24h: commodity avg `0.0791` n `13`; crypto_alt avg `-3.1998` n `239`; crypto_major avg `-1.4895` n `8`; equity avg `0.1311` n `168`; fx avg `0.0072` n `6`; index avg `0.0058` n `27`; metal avg `0.0152` n `20`; unknown avg `0.8805` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1513`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
