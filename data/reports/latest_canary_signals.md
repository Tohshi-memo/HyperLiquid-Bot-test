# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T22:22:38.554296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `0.0433` n `240`; crypto_major avg `0.1738` n `8`; equity avg `-0.0046` n `170`; fx avg `-0.0051` n `6`; index avg `0.0018` n `27`; metal avg `0.01` n `21`; unknown avg `0.1297` n `1288`
- 1h: commodity avg `0.0188` n `13`; crypto_alt avg `0.4365` n `240`; crypto_major avg `0.089` n `8`; equity avg `-0.0823` n `170`; fx avg `-0.0013` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.3345` n `1262`
- 4h: commodity avg `0.0358` n `13`; crypto_alt avg `0.7514` n `240`; crypto_major avg `1.0542` n `8`; equity avg `0.0713` n `170`; fx avg `0.0036` n `6`; index avg `0.0078` n `27`; metal avg `0.0162` n `21`; unknown avg `9.277` n `1114`
- 24h: commodity avg `-0.0752` n `13`; crypto_alt avg `1.8317` n `240`; crypto_major avg `2.4821` n `8`; equity avg `0.3964` n `170`; fx avg `0.0158` n `6`; index avg `0.032` n `27`; metal avg `0.0312` n `21`; unknown avg `9.851` n `943`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
