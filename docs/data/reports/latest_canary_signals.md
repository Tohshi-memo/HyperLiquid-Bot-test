# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T08:22:33.948172+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `-0.0582` n `240`; crypto_major avg `0.0484` n `8`; equity avg `-0.0011` n `212`; fx avg `0.0005` n `6`; index avg `0.0003` n `27`; metal avg `0.0024` n `21`; unknown avg `0.0252` n `1493`
- 1h: commodity avg `0.0133` n `13`; crypto_alt avg `-0.11` n `240`; crypto_major avg `0.1073` n `8`; equity avg `-0.0106` n `212`; fx avg `0.0023` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0006` n `21`; unknown avg `1.2441` n `1417`
- 4h: commodity avg `0.0058` n `13`; crypto_alt avg `0.3374` n `240`; crypto_major avg `0.3132` n `8`; equity avg `0.061` n `212`; fx avg `-0.013` n `6`; index avg `0.016` n `27`; metal avg `0.0097` n `21`; unknown avg `115.6836` n `1391`
- 24h: commodity avg `0.3359` n `13`; crypto_alt avg `-1.5515` n `240`; crypto_major avg `-1.8371` n `8`; equity avg `-0.6155` n `212`; fx avg `0.0122` n `6`; index avg `-0.0669` n `27`; metal avg `0.0591` n `21`; unknown avg `6.9667` n `1040`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
