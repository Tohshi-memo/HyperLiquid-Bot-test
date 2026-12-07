# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T01:37:30.766489+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1126` n `13`; crypto_alt avg `0.1062` n `240`; crypto_major avg `0.2824` n `8`; equity avg `0.544` n `169`; fx avg `-0.0188` n `6`; index avg `0.0695` n `27`; metal avg `-0.0801` n `21`; unknown avg `-0.0566` n `1269`
- 1h: commodity avg `0.2308` n `13`; crypto_alt avg `0.0706` n `240`; crypto_major avg `-0.3769` n `8`; equity avg `-0.2478` n `169`; fx avg `-0.0168` n `6`; index avg `-0.0285` n `27`; metal avg `-0.3224` n `21`; unknown avg `0.2717` n `1249`
- 4h: commodity avg `0.0646` n `13`; crypto_alt avg `-0.2048` n `240`; crypto_major avg `-0.8665` n `8`; equity avg `-0.9715` n `169`; fx avg `-0.0717` n `6`; index avg `-0.1084` n `27`; metal avg `-0.0728` n `21`; unknown avg `19.6591` n `1197`
- 24h: commodity avg `0.148` n `13`; crypto_alt avg `3.6038` n `240`; crypto_major avg `4.857` n `8`; equity avg `0.4126` n `169`; fx avg `-0.0631` n `6`; index avg `0.0825` n `27`; metal avg `0.0856` n `21`; unknown avg `65.7811` n `1023`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1446`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
