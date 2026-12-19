# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T09:22:49.369777+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0161` n `13`; crypto_alt avg `-0.0331` n `240`; crypto_major avg `-0.0842` n `8`; equity avg `-0.018` n `170`; fx avg `0.0` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.2924` n `1270`
- 1h: commodity avg `-0.0164` n `13`; crypto_alt avg `0.1234` n `240`; crypto_major avg `-0.3163` n `8`; equity avg `-0.081` n `170`; fx avg `-0.0046` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0036` n `21`; unknown avg `0.4578` n `1222`
- 4h: commodity avg `-0.0296` n `13`; crypto_alt avg `0.4778` n `240`; crypto_major avg `0.504` n `8`; equity avg `0.017` n `170`; fx avg `-0.0181` n `6`; index avg `0.0018` n `27`; metal avg `0.0202` n `21`; unknown avg `0.1806` n `1168`
- 24h: commodity avg `0.1931` n `13`; crypto_alt avg `4.6877` n `240`; crypto_major avg `5.9792` n `8`; equity avg `3.1421` n `170`; fx avg `-0.0722` n `6`; index avg `0.2152` n `27`; metal avg `0.2451` n `21`; unknown avg `8.2382` n `975`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
