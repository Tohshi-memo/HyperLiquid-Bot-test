# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T22:52:34.470120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0076` n `13`; crypto_alt avg `0.0494` n `240`; crypto_major avg `0.03` n `8`; equity avg `0.005` n `170`; fx avg `-0.0005` n `6`; index avg `0.0002` n `27`; metal avg `-0.0045` n `21`; unknown avg `-0.0006` n `1280`
- 1h: commodity avg `0.027` n `13`; crypto_alt avg `0.1625` n `240`; crypto_major avg `-0.1478` n `8`; equity avg `-0.0698` n `170`; fx avg `0.0009` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0097` n `21`; unknown avg `1.5343` n `1258`
- 4h: commodity avg `0.0374` n `13`; crypto_alt avg `0.9692` n `240`; crypto_major avg `0.7411` n `8`; equity avg `0.0843` n `170`; fx avg `0.0052` n `6`; index avg `0.0105` n `27`; metal avg `0.0004` n `21`; unknown avg `8.5016` n `1106`
- 24h: commodity avg `-0.0573` n `13`; crypto_alt avg `2.0307` n `240`; crypto_major avg `2.428` n `8`; equity avg `0.3511` n `170`; fx avg `0.0144` n `6`; index avg `0.0222` n `27`; metal avg `0.0275` n `21`; unknown avg `25.9138` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
