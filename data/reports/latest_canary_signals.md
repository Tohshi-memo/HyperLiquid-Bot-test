# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T11:52:34.249236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0471` n `13`; crypto_alt avg `0.3411` n `240`; crypto_major avg `0.4223` n `8`; equity avg `0.3156` n `168`; fx avg `0.0043` n `6`; index avg `0.0237` n `27`; metal avg `0.0309` n `21`; unknown avg `1.8466` n `1267`
- 1h: commodity avg `-0.045` n `13`; crypto_alt avg `0.5656` n `240`; crypto_major avg `0.6402` n `8`; equity avg `0.5797` n `168`; fx avg `0.0347` n `6`; index avg `0.0627` n `27`; metal avg `0.0493` n `21`; unknown avg `41.9659` n `1213`
- 4h: commodity avg `0.205` n `13`; crypto_alt avg `0.3225` n `240`; crypto_major avg `-0.2055` n `8`; equity avg `0.2974` n `168`; fx avg `0.1096` n `6`; index avg `0.0307` n `27`; metal avg `0.2277` n `21`; unknown avg `52.0276` n `1193`
- 24h: commodity avg `1.2251` n `13`; crypto_alt avg `-0.9727` n `240`; crypto_major avg `-1.4057` n `8`; equity avg `-0.9123` n `168`; fx avg `0.0378` n `6`; index avg `-0.0412` n `27`; metal avg `-0.1225` n `21`; unknown avg `4.247` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
