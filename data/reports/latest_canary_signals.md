# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T09:07:31.753793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0457` n `13`; crypto_alt avg `-0.0633` n `240`; crypto_major avg `-0.1192` n `8`; equity avg `-0.029` n `198`; fx avg `0.0024` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0056` n `21`; unknown avg `1.0096` n `1342`
- 1h: commodity avg `-0.0444` n `13`; crypto_alt avg `-0.063` n `240`; crypto_major avg `0.0368` n `8`; equity avg `-0.0415` n `198`; fx avg `0.0034` n `6`; index avg `-0.0112` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.0714` n `1344`
- 4h: commodity avg `0.0121` n `13`; crypto_alt avg `0.5198` n `240`; crypto_major avg `0.6462` n `8`; equity avg `-0.1387` n `198`; fx avg `0.017` n `6`; index avg `-0.0402` n `27`; metal avg `0.0114` n `21`; unknown avg `56.4115` n `1270`
- 24h: commodity avg `-0.2876` n `13`; crypto_alt avg `1.548` n `240`; crypto_major avg `1.8296` n `8`; equity avg `0.2339` n `198`; fx avg `0.066` n `6`; index avg `-0.0063` n `27`; metal avg `-0.1034` n `21`; unknown avg `0.9933` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
