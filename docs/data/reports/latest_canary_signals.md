# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T16:37:41.283354+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.005` n `13`; crypto_alt avg `0.1359` n `240`; crypto_major avg `0.2369` n `8`; equity avg `0.0579` n `188`; fx avg `-0.0004` n `6`; index avg `0.0107` n `27`; metal avg `0.0279` n `21`; unknown avg `1.0941` n `1366`
- 1h: commodity avg `-0.0598` n `13`; crypto_alt avg `-0.4888` n `240`; crypto_major avg `-0.2687` n `8`; equity avg `-0.4052` n `188`; fx avg `-0.0304` n `6`; index avg `-0.03` n `27`; metal avg `-0.1854` n `21`; unknown avg `0.0375` n `1328`
- 4h: commodity avg `0.3145` n `13`; crypto_alt avg `-0.5586` n `240`; crypto_major avg `-0.2717` n `8`; equity avg `-0.6487` n `188`; fx avg `-0.0362` n `6`; index avg `-0.0063` n `27`; metal avg `0.1102` n `21`; unknown avg `0.449` n `1326`
- 24h: commodity avg `0.9725` n `13`; crypto_alt avg `-0.8187` n `240`; crypto_major avg `-0.3392` n `8`; equity avg `-2.441` n `188`; fx avg `0.0365` n `6`; index avg `-0.1916` n `27`; metal avg `-0.2749` n `21`; unknown avg `0.4658` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
