# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T18:37:29.485521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0065` n `13`; crypto_alt avg `-0.0525` n `240`; crypto_major avg `-0.0184` n `8`; equity avg `-0.0276` n `170`; fx avg `0.0` n `6`; index avg `0.0009` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.2854` n `1287`
- 1h: commodity avg `-0.0228` n `13`; crypto_alt avg `-0.2332` n `240`; crypto_major avg `-0.1046` n `8`; equity avg `-0.0442` n `170`; fx avg `-0.0013` n `6`; index avg `-0.0007` n `27`; metal avg `0.0036` n `21`; unknown avg `-0.519` n `1267`
- 4h: commodity avg `-0.0121` n `13`; crypto_alt avg `-0.6232` n `240`; crypto_major avg `0.2947` n `8`; equity avg `0.0966` n `170`; fx avg `0.0078` n `6`; index avg `0.0128` n `27`; metal avg `0.0071` n `21`; unknown avg `-0.1986` n `1229`
- 24h: commodity avg `0.0334` n `13`; crypto_alt avg `-0.9039` n `240`; crypto_major avg `0.2147` n `8`; equity avg `-0.3478` n `170`; fx avg `-0.0084` n `6`; index avg `-0.0118` n `27`; metal avg `-0.0023` n `21`; unknown avg `4.6457` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0506`, n `668`, weak_sample_signal
