# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T10:52:27.685498+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0341` n `13`; crypto_alt avg `0.0499` n `239`; crypto_major avg `0.1545` n `8`; equity avg `0.231` n `168`; fx avg `0.0048` n `6`; index avg `0.0133` n `27`; metal avg `0.0047` n `21`; unknown avg `-0.0489` n `1267`
- 1h: commodity avg `0.072` n `13`; crypto_alt avg `0.0422` n `239`; crypto_major avg `0.1723` n `8`; equity avg `0.9093` n `168`; fx avg `0.025` n `6`; index avg `0.0669` n `27`; metal avg `0.0892` n `21`; unknown avg `-0.0661` n `1259`
- 4h: commodity avg `-0.0637` n `13`; crypto_alt avg `0.4336` n `239`; crypto_major avg `0.7346` n `8`; equity avg `1.5236` n `168`; fx avg `0.0884` n `6`; index avg `0.1041` n `27`; metal avg `0.203` n `21`; unknown avg `3.9486` n `1241`
- 24h: commodity avg `-0.1891` n `13`; crypto_alt avg `2.3582` n `239`; crypto_major avg `2.353` n `8`; equity avg `2.5064` n `168`; fx avg `0.0237` n `6`; index avg `0.1762` n `27`; metal avg `-0.0171` n `21`; unknown avg `91.3955` n `1095`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
