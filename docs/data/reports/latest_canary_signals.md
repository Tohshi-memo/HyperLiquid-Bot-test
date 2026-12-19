# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T05:07:43.142010+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `0.0563` n `240`; crypto_major avg `0.046` n `8`; equity avg `0.0408` n `170`; fx avg `0.0022` n `6`; index avg `0.0028` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.1524` n `1260`
- 1h: commodity avg `-0.0108` n `13`; crypto_alt avg `0.2752` n `240`; crypto_major avg `-0.0465` n `8`; equity avg `0.0333` n `170`; fx avg `0.0` n `6`; index avg `0.0065` n `27`; metal avg `-0.0104` n `21`; unknown avg `62.263` n `1250`
- 4h: commodity avg `-0.0734` n `13`; crypto_alt avg `1.1736` n `240`; crypto_major avg `1.07` n `8`; equity avg `0.1037` n `170`; fx avg `0.0057` n `6`; index avg `0.0205` n `27`; metal avg `0.0224` n `21`; unknown avg `7.7426` n `1229`
- 24h: commodity avg `-0.0987` n `13`; crypto_alt avg `3.738` n `240`; crypto_major avg `5.4818` n `8`; equity avg `3.8115` n `170`; fx avg `0.0174` n `6`; index avg `0.2972` n `27`; metal avg `0.1069` n `21`; unknown avg `237.6167` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
