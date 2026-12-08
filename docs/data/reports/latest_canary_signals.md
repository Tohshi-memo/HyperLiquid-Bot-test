# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T04:37:29.997355+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0155` n `13`; crypto_alt avg `0.0368` n `240`; crypto_major avg `0.1671` n `8`; equity avg `0.185` n `169`; fx avg `0.0216` n `6`; index avg `0.0292` n `27`; metal avg `0.0417` n `21`; unknown avg `0.1018` n `1272`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `0.2104` n `240`; crypto_major avg `0.37` n `8`; equity avg `0.1442` n `169`; fx avg `0.0191` n `6`; index avg `0.0217` n `27`; metal avg `-0.0607` n `21`; unknown avg `0.4392` n `1240`
- 4h: commodity avg `0.024` n `13`; crypto_alt avg `0.6003` n `240`; crypto_major avg `0.3757` n `8`; equity avg `1.1522` n `169`; fx avg `0.0914` n `6`; index avg `0.1061` n `27`; metal avg `0.1276` n `21`; unknown avg `-0.0273` n `1240`
- 24h: commodity avg `-1.1477` n `13`; crypto_alt avg `0.5059` n `240`; crypto_major avg `-1.6983` n `8`; equity avg `2.7148` n `169`; fx avg `0.0964` n `6`; index avg `0.0064` n `27`; metal avg `-0.0942` n `21`; unknown avg `173.8604` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1408`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
