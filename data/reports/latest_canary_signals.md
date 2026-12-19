# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T06:52:47.133657+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.025` n `240`; crypto_major avg `0.0714` n `8`; equity avg `-0.02` n `170`; fx avg `-0.0008` n `6`; index avg `0.0016` n `27`; metal avg `0.0026` n `21`; unknown avg `0.0771` n `1280`
- 1h: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.1005` n `240`; crypto_major avg `-0.0468` n `8`; equity avg `0.0369` n `170`; fx avg `-0.0025` n `6`; index avg `-0.005` n `27`; metal avg `-0.0059` n `21`; unknown avg `-0.1049` n `1236`
- 4h: commodity avg `-0.1074` n `13`; crypto_alt avg `0.5267` n `240`; crypto_major avg `0.6852` n `8`; equity avg `0.179` n `170`; fx avg `-0.0042` n `6`; index avg `0.007` n `27`; metal avg `0.0098` n `21`; unknown avg `0.0731` n `1212`
- 24h: commodity avg `-0.1164` n `13`; crypto_alt avg `3.77` n `240`; crypto_major avg `5.5086` n `8`; equity avg `4.0404` n `170`; fx avg `-0.0164` n `6`; index avg `0.3232` n `27`; metal avg `0.0533` n `21`; unknown avg `215.887` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
