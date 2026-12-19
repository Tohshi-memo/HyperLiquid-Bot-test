# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T07:52:47.216618+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.034` n `13`; crypto_alt avg `0.2115` n `240`; crypto_major avg `0.3407` n `8`; equity avg `0.0078` n `170`; fx avg `-0.0201` n `6`; index avg `0.0017` n `27`; metal avg `-0.0017` n `21`; unknown avg `1.5575` n `1276`
- 1h: commodity avg `0.0085` n `13`; crypto_alt avg `0.299` n `240`; crypto_major avg `0.4079` n `8`; equity avg `0.0295` n `170`; fx avg `-0.021` n `6`; index avg `0.0118` n `27`; metal avg `-0.0006` n `21`; unknown avg `-0.218` n `1258`
- 4h: commodity avg `-0.0693` n `13`; crypto_alt avg `0.6039` n `240`; crypto_major avg `0.783` n `8`; equity avg `0.1371` n `170`; fx avg `-0.0264` n `6`; index avg `0.0084` n `27`; metal avg `0.0028` n `21`; unknown avg `0.032` n `1216`
- 24h: commodity avg `-0.0324` n `13`; crypto_alt avg `4.0322` n `240`; crypto_major avg `6.0444` n `8`; equity avg `3.9015` n `170`; fx avg `-0.0171` n `6`; index avg `0.3025` n `27`; metal avg `0.1385` n `21`; unknown avg `210.1686` n `975`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
