# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T00:37:29.864453+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0197` n `13`; crypto_alt avg `-0.1837` n `240`; crypto_major avg `-0.1859` n `8`; equity avg `-0.4029` n `169`; fx avg `-0.0101` n `6`; index avg `-0.0618` n `27`; metal avg `-0.0346` n `21`; unknown avg `0.5043` n `1271`
- 1h: commodity avg `0.0172` n `13`; crypto_alt avg `0.2266` n `240`; crypto_major avg `0.3492` n `8`; equity avg `-0.5504` n `169`; fx avg `-0.019` n `6`; index avg `-0.0805` n `27`; metal avg `0.0961` n `21`; unknown avg `130.503` n `1237`
- 4h: commodity avg `-0.1357` n `13`; crypto_alt avg `-0.5292` n `240`; crypto_major avg `-0.7827` n `8`; equity avg `-0.9446` n `169`; fx avg `-0.0799` n `6`; index avg `-0.1149` n `27`; metal avg `0.2282` n `21`; unknown avg `0.8579` n `1191`
- 24h: commodity avg `-0.0822` n `13`; crypto_alt avg `3.9271` n `240`; crypto_major avg `6.0671` n `8`; equity avg `0.9908` n `169`; fx avg `-0.0397` n `6`; index avg `0.1316` n `27`; metal avg `0.3968` n `21`; unknown avg `64.9923` n `1035`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1565`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1503`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
