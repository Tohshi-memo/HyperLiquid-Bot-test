# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T08:22:27.052950+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0471` n `13`; crypto_alt avg `-0.0973` n `240`; crypto_major avg `-0.2099` n `8`; equity avg `-0.1208` n `168`; fx avg `0.0077` n `6`; index avg `-0.0173` n `27`; metal avg `-0.0024` n `21`; unknown avg `9.2818` n `1257`
- 1h: commodity avg `0.1223` n `13`; crypto_alt avg `0.5577` n `240`; crypto_major avg `0.7299` n `8`; equity avg `0.3651` n `168`; fx avg `0.0217` n `6`; index avg `0.033` n `27`; metal avg `0.1304` n `21`; unknown avg `164.9103` n `1233`
- 4h: commodity avg `0.2002` n `13`; crypto_alt avg `0.2209` n `240`; crypto_major avg `0.4301` n `8`; equity avg `-0.2479` n `168`; fx avg `0.0326` n `6`; index avg `-0.0162` n `27`; metal avg `0.1877` n `21`; unknown avg `51.477` n `1210`
- 24h: commodity avg `1.0844` n `13`; crypto_alt avg `-0.281` n `240`; crypto_major avg `-0.1536` n `8`; equity avg `0.5701` n `168`; fx avg `-0.0096` n `6`; index avg `0.0615` n `27`; metal avg `-0.0406` n `21`; unknown avg `3.0204` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0524`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0431`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0422`, n `668`, weak_sample_signal
