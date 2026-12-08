# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T14:07:29.980003+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `-0.0563` n `240`; crypto_major avg `-0.3097` n `8`; equity avg `-0.1326` n `169`; fx avg `0.0056` n `6`; index avg `-0.0214` n `27`; metal avg `-0.0797` n `21`; unknown avg `0.578` n `1252`
- 1h: commodity avg `-0.0186` n `13`; crypto_alt avg `0.0199` n `240`; crypto_major avg `-0.1111` n `8`; equity avg `-0.5296` n `169`; fx avg `0.0163` n `6`; index avg `-0.065` n `27`; metal avg `-0.027` n `21`; unknown avg `0.5166` n `1252`
- 4h: commodity avg `0.0632` n `13`; crypto_alt avg `-0.0175` n `240`; crypto_major avg `-0.0077` n `8`; equity avg `-0.5704` n `169`; fx avg `-0.0051` n `6`; index avg `-0.0514` n `27`; metal avg `-0.207` n `21`; unknown avg `0.2313` n `1240`
- 24h: commodity avg `-0.3344` n `13`; crypto_alt avg `2.3045` n `240`; crypto_major avg `0.2757` n `8`; equity avg `3.5961` n `169`; fx avg `0.0982` n `6`; index avg `0.0566` n `27`; metal avg `-0.0877` n `21`; unknown avg `9.2475` n `1128`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
