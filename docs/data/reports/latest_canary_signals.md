# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T14:45:12.913384+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0029` n `13`; crypto_alt avg `-0.0413` n `240`; crypto_major avg `0.0495` n `8`; equity avg `-0.0116` n `170`; fx avg `0.0007` n `6`; index avg `0.001` n `27`; metal avg `0.0012` n `21`; unknown avg `0.3544` n `1288`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `0.0208` n `240`; crypto_major avg `0.0758` n `8`; equity avg `-0.0384` n `170`; fx avg `0.0034` n `6`; index avg `-0.008` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.8175` n `1268`
- 4h: commodity avg `0.0154` n `13`; crypto_alt avg `-0.072` n `240`; crypto_major avg `0.0945` n `8`; equity avg `-0.0019` n `170`; fx avg `0.0065` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0052` n `21`; unknown avg `0.7717` n `1254`
- 24h: commodity avg `-0.077` n `13`; crypto_alt avg `3.3624` n `240`; crypto_major avg `5.0351` n `8`; equity avg `1.725` n `170`; fx avg `0.0025` n `6`; index avg `0.1422` n `27`; metal avg `0.3092` n `21`; unknown avg `5.0526` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
