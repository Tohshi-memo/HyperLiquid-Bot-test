# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T10:07:33.650207+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `-0.079` n `240`; crypto_major avg `-0.0992` n `8`; equity avg `-0.0042` n `170`; fx avg `0.0088` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.1389` n `1242`
- 1h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.108` n `240`; crypto_major avg `-0.0704` n `8`; equity avg `-0.0465` n `170`; fx avg `0.0004` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0047` n `21`; unknown avg `-0.1643` n `1228`
- 4h: commodity avg `-0.0006` n `13`; crypto_alt avg `0.4143` n `240`; crypto_major avg `0.1621` n `8`; equity avg `-0.0165` n `170`; fx avg `-0.0182` n `6`; index avg `0.0039` n `27`; metal avg `0.0086` n `21`; unknown avg `-0.0096` n `1160`
- 24h: commodity avg `0.1052` n `13`; crypto_alt avg `4.8039` n `240`; crypto_major avg `6.3672` n `8`; equity avg `3.1175` n `170`; fx avg `-0.0831` n `6`; index avg `0.219` n `27`; metal avg `0.3104` n `21`; unknown avg `3.0365` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
