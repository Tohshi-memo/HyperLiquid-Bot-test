# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T19:37:31.586542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.0952` n `240`; crypto_major avg `-0.0033` n `8`; equity avg `0.0005` n `170`; fx avg `0.0033` n `6`; index avg `-0.0037` n `27`; metal avg `0.0003` n `21`; unknown avg `0.6662` n `1277`
- 1h: commodity avg `-0.0006` n `13`; crypto_alt avg `0.3289` n `240`; crypto_major avg `0.4339` n `8`; equity avg `0.1884` n `170`; fx avg `0.0069` n `6`; index avg `0.0076` n `27`; metal avg `0.0074` n `21`; unknown avg `0.0467` n `1259`
- 4h: commodity avg `-0.0121` n `13`; crypto_alt avg `0.2128` n `240`; crypto_major avg `0.9739` n `8`; equity avg `0.3251` n `170`; fx avg `0.0075` n `6`; index avg `0.0252` n `27`; metal avg `0.0266` n `21`; unknown avg `0.3521` n `1217`
- 24h: commodity avg `0.0358` n `13`; crypto_alt avg `-0.7554` n `240`; crypto_major avg `0.0169` n `8`; equity avg `-0.2194` n `170`; fx avg `0.005` n `6`; index avg `-0.0064` n `27`; metal avg `0.0009` n `21`; unknown avg `-0.3272` n `992`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0818`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0702`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0666`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0647`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0581`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0558`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.055`, n `669`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0508`, n `669`, weak_sample_signal
