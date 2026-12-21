# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T01:37:31.942622+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.069` n `13`; crypto_alt avg `-0.0232` n `240`; crypto_major avg `0.1197` n `8`; equity avg `-0.0266` n `170`; fx avg `-0.0326` n `6`; index avg `-0.0006` n `27`; metal avg `0.0291` n `21`; unknown avg `-0.1258` n `1283`
- 1h: commodity avg `0.0402` n `13`; crypto_alt avg `-0.4592` n `240`; crypto_major avg `-0.4898` n `8`; equity avg `-0.4409` n `170`; fx avg `0.0162` n `6`; index avg `-0.0449` n `27`; metal avg `-0.0367` n `21`; unknown avg `0.544` n `1265`
- 4h: commodity avg `0.0043` n `13`; crypto_alt avg `-0.6169` n `240`; crypto_major avg `-0.5908` n `8`; equity avg `-0.3755` n `170`; fx avg `-0.0481` n `6`; index avg `-0.0442` n `27`; metal avg `0.3104` n `21`; unknown avg `0.5529` n `1209`
- 24h: commodity avg `-0.0257` n `13`; crypto_alt avg `-2.7602` n `240`; crypto_major avg `-1.9022` n `8`; equity avg `-0.8342` n `170`; fx avg `-0.0586` n `6`; index avg `-0.0705` n `27`; metal avg `0.2965` n `21`; unknown avg `1.3341` n `992`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1139`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0841`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0798`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0755`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0752`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.074`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0675`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0659`, n `669`, weak_sample_signal
