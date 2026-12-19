# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T06:22:55.713566+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `-0.0459` n `240`; crypto_major avg `-0.1852` n `8`; equity avg `0.0227` n `170`; fx avg `-0.003` n `6`; index avg `0.0031` n `27`; metal avg `-0.0047` n `21`; unknown avg `11.9574` n `1272`
- 1h: commodity avg `-0.0255` n `13`; crypto_alt avg `-0.0557` n `240`; crypto_major avg `0.1685` n `8`; equity avg `0.0276` n `170`; fx avg `-0.0025` n `6`; index avg `0.0001` n `27`; metal avg `0.006` n `21`; unknown avg `-0.157` n `1238`
- 4h: commodity avg `-0.0934` n `13`; crypto_alt avg `0.2014` n `240`; crypto_major avg `-0.0308` n `8`; equity avg `0.0588` n `170`; fx avg `-0.0009` n `6`; index avg `0.0102` n `27`; metal avg `-0.0027` n `21`; unknown avg `0.1592` n `1214`
- 24h: commodity avg `-0.0652` n `13`; crypto_alt avg `3.5281` n `240`; crypto_major avg `5.137` n `8`; equity avg `3.885` n `170`; fx avg `0.0227` n `6`; index avg `0.3136` n `27`; metal avg `0.0423` n `21`; unknown avg `215.6119` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
