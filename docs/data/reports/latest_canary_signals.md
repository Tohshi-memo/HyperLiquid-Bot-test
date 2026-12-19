# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T22:37:35.976823+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `0.0766` n `240`; crypto_major avg `-0.0377` n `8`; equity avg `0.0005` n `170`; fx avg `0.0038` n `6`; index avg `-0.0021` n `27`; metal avg `-0.004` n `21`; unknown avg `0.328` n `1284`
- 1h: commodity avg `0.0206` n `13`; crypto_alt avg `0.4772` n `240`; crypto_major avg `0.0396` n `8`; equity avg `-0.0506` n `170`; fx avg `0.0021` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0031` n `21`; unknown avg `3.0102` n `1262`
- 4h: commodity avg `0.0299` n `13`; crypto_alt avg `0.8474` n `240`; crypto_major avg `0.9142` n `8`; equity avg `0.0736` n `170`; fx avg `0.0003` n `6`; index avg `0.0079` n `27`; metal avg `0.0095` n `21`; unknown avg `9.2574` n `1114`
- 24h: commodity avg `-0.0677` n `13`; crypto_alt avg `2.1796` n `240`; crypto_major avg `2.6406` n `8`; equity avg `0.397` n `170`; fx avg `0.018` n `6`; index avg `0.0303` n `27`; metal avg `0.0332` n `21`; unknown avg `10.3028` n `945`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
