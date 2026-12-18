# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T22:52:31.636990+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.1847` n `240`; crypto_major avg `0.2385` n `8`; equity avg `0.0509` n `170`; fx avg `0.0031` n `6`; index avg `0.0083` n `27`; metal avg `0.0012` n `21`; unknown avg `0.0607` n `1271`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `0.2934` n `240`; crypto_major avg `0.4075` n `8`; equity avg `0.0206` n `170`; fx avg `0.0434` n `6`; index avg `-0.011` n `27`; metal avg `-0.015` n `21`; unknown avg `4.0128` n `1235`
- 4h: commodity avg `-0.0675` n `13`; crypto_alt avg `0.2154` n `240`; crypto_major avg `0.5526` n `8`; equity avg `0.4304` n `170`; fx avg `0.0577` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0068` n `21`; unknown avg `18.7361` n `1059`
- 24h: commodity avg `-0.0713` n `13`; crypto_alt avg `0.9586` n `240`; crypto_major avg `1.2929` n `8`; equity avg `2.309` n `170`; fx avg `-0.0071` n `6`; index avg `0.133` n `27`; metal avg `-0.1429` n `21`; unknown avg `17.8139` n `957`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
