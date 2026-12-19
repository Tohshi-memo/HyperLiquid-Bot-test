# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T06:07:34.045493+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.1166` n `240`; crypto_major avg `-0.0847` n `8`; equity avg `-0.0165` n `170`; fx avg `0.0013` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0025` n `21`; unknown avg `-0.0013` n `1236`
- 1h: commodity avg `-0.025` n `13`; crypto_alt avg `0.0487` n `240`; crypto_major avg `0.3861` n `8`; equity avg `0.0027` n `170`; fx avg `-0.0009` n `6`; index avg `-0.0034` n `27`; metal avg `0.0056` n `21`; unknown avg `-0.0276` n `1234`
- 4h: commodity avg `-0.0836` n `13`; crypto_alt avg `0.1778` n `240`; crypto_major avg `0.0629` n `8`; equity avg `-0.0916` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0008` n `27`; metal avg `0.0004` n `21`; unknown avg `0.1453` n `1212`
- 24h: commodity avg `-0.0947` n `13`; crypto_alt avg `3.7779` n `240`; crypto_major avg `5.6622` n `8`; equity avg `4.0575` n `170`; fx avg `0.0101` n `6`; index avg `0.335` n `27`; metal avg `0.1006` n `21`; unknown avg `215.8267` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
