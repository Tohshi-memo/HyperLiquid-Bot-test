# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T03:52:25.854542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `0.1322` n `239`; crypto_major avg `0.0867` n `8`; equity avg `0.1164` n `168`; fx avg `-0.0006` n `6`; index avg `0.0078` n `27`; metal avg `0.0118` n `20`; unknown avg `0.0823` n `1264`
- 1h: commodity avg `-0.0041` n `13`; crypto_alt avg `0.0534` n `239`; crypto_major avg `-0.0246` n `8`; equity avg `0.1902` n `168`; fx avg `0.0075` n `6`; index avg `0.0152` n `27`; metal avg `0.0085` n `20`; unknown avg `0.2377` n `1258`
- 4h: commodity avg `-0.0942` n `13`; crypto_alt avg `-0.3096` n `239`; crypto_major avg `-0.2013` n `8`; equity avg `0.4457` n `168`; fx avg `0.0096` n `6`; index avg `0.0418` n `27`; metal avg `0.0116` n `20`; unknown avg `201.838` n `1248`
- 24h: commodity avg `0.0804` n `13`; crypto_alt avg `-3.0744` n `239`; crypto_major avg `-1.3749` n `8`; equity avg `0.2761` n `168`; fx avg `-0.0023` n `6`; index avg `0.0133` n `27`; metal avg `0.0301` n `20`; unknown avg `47.7002` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
