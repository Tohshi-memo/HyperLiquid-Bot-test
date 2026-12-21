# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T23:37:44.303505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `-0.1993` n `240`; crypto_major avg `-0.1193` n `8`; equity avg `-0.1082` n `188`; fx avg `0.0021` n `6`; index avg `-0.02` n `27`; metal avg `-0.0036` n `21`; unknown avg `0.1638` n `1292`
- 1h: commodity avg `-0.0076` n `13`; crypto_alt avg `-0.1849` n `240`; crypto_major avg `-0.1679` n `8`; equity avg `0.2743` n `188`; fx avg `0.0071` n `6`; index avg `0.0274` n `27`; metal avg `0.0259` n `21`; unknown avg `3.3338` n `1256`
- 4h: commodity avg `0.1346` n `13`; crypto_alt avg `0.2915` n `240`; crypto_major avg `0.5303` n `8`; equity avg `0.4494` n `188`; fx avg `-0.0017` n `6`; index avg `0.0521` n `27`; metal avg `0.0431` n `21`; unknown avg `3.3585` n `1074`
- 24h: commodity avg `0.3819` n `13`; crypto_alt avg `-2.5469` n `240`; crypto_major avg `-2.2846` n `8`; equity avg `0.2628` n `187`; fx avg `-0.0851` n `6`; index avg `0.0294` n `27`; metal avg `-0.3533` n `21`; unknown avg `1.4079` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
