# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T10:37:53.592736+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `0.0934` n `240`; crypto_major avg `-0.074` n `8`; equity avg `-0.0035` n `212`; fx avg `0.0034` n `6`; index avg `0.0013` n `27`; metal avg `0.0041` n `21`; unknown avg `-0.0429` n `1505`
- 1h: commodity avg `-0.0634` n `13`; crypto_alt avg `0.4145` n `240`; crypto_major avg `0.248` n `8`; equity avg `-0.0` n `212`; fx avg `0.0006` n `6`; index avg `0.0006` n `27`; metal avg `0.0112` n `21`; unknown avg `0.5916` n `1483`
- 4h: commodity avg `-0.0566` n `13`; crypto_alt avg `0.4084` n `240`; crypto_major avg `0.4434` n `8`; equity avg `-0.0427` n `212`; fx avg `0.0008` n `6`; index avg `0.0005` n `27`; metal avg `0.0088` n `21`; unknown avg `0.5711` n `1415`
- 24h: commodity avg `-0.0839` n `13`; crypto_alt avg `-0.9729` n `240`; crypto_major avg `-0.9428` n `8`; equity avg `-0.6211` n `212`; fx avg `-0.0874` n `6`; index avg `-0.0702` n `27`; metal avg `0.2246` n `21`; unknown avg `-0.176` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1501`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1321`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.131`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
