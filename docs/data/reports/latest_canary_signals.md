# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T10:37:33.316329+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `0.0834` n `240`; crypto_major avg `0.1802` n `8`; equity avg `0.0158` n `170`; fx avg `0.0` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0034` n `21`; unknown avg `3.85` n `1284`
- 1h: commodity avg `0.0074` n `13`; crypto_alt avg `-0.2009` n `240`; crypto_major avg `-0.0009` n `8`; equity avg `-0.0467` n `170`; fx avg `-0.004` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0109` n `21`; unknown avg `4.0768` n `1244`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `0.2559` n `240`; crypto_major avg `0.2049` n `8`; equity avg `-0.0942` n `170`; fx avg `-0.0198` n `6`; index avg `0.006` n `27`; metal avg `0.0091` n `21`; unknown avg `4.1341` n `1162`
- 24h: commodity avg `0.1317` n `13`; crypto_alt avg `4.4657` n `240`; crypto_major avg `6.2715` n `8`; equity avg `2.9968` n `170`; fx avg `-0.1114` n `6`; index avg `0.2128` n `27`; metal avg `0.2954` n `21`; unknown avg `3.3176` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
