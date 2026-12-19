# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T11:07:31.483778+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0001` n `13`; crypto_alt avg `0.067` n `240`; crypto_major avg `0.1462` n `8`; equity avg `0.0399` n `170`; fx avg `0.0` n `6`; index avg `0.0011` n `27`; metal avg `0.0029` n `21`; unknown avg `0.4704` n `1270`
- 1h: commodity avg `0.0001` n `13`; crypto_alt avg `-0.2141` n `240`; crypto_major avg `0.1523` n `8`; equity avg `0.0453` n `170`; fx avg `-0.0046` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0035` n `21`; unknown avg `2.0802` n `1266`
- 4h: commodity avg `0.0127` n `13`; crypto_alt avg `0.1553` n `240`; crypto_major avg `0.2182` n `8`; equity avg `-0.026` n `170`; fx avg `-0.0175` n `6`; index avg `0.0032` n `27`; metal avg `0.0081` n `21`; unknown avg `2.1095` n `1164`
- 24h: commodity avg `0.1205` n `13`; crypto_alt avg `4.1449` n `240`; crypto_major avg `5.7107` n `8`; equity avg `3.1673` n `170`; fx avg `-0.0984` n `6`; index avg `0.2392` n `27`; metal avg `0.2572` n `21`; unknown avg `13.4108` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
