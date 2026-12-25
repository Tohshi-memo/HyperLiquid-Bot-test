# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T12:22:30.723297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.03` n `13`; crypto_alt avg `-0.0995` n `240`; crypto_major avg `-0.2215` n `8`; equity avg `-0.0125` n `198`; fx avg `-0.0003` n `6`; index avg `0.0001` n `27`; metal avg `0.0106` n `21`; unknown avg `228.4617` n `1369`
- 1h: commodity avg `0.1499` n `13`; crypto_alt avg `0.0149` n `240`; crypto_major avg `0.0373` n `8`; equity avg `0.0455` n `198`; fx avg `-0.0094` n `6`; index avg `0.0115` n `27`; metal avg `0.0277` n `21`; unknown avg `0.0744` n `1340`
- 4h: commodity avg `0.1149` n `13`; crypto_alt avg `0.3258` n `240`; crypto_major avg `0.8171` n `8`; equity avg `0.1228` n `198`; fx avg `-0.0322` n `6`; index avg `0.0182` n `27`; metal avg `0.0335` n `21`; unknown avg `0.6313` n `1328`
- 24h: commodity avg `-0.1695` n `13`; crypto_alt avg `1.5388` n `240`; crypto_major avg `2.3395` n `8`; equity avg `0.2126` n `198`; fx avg `-0.0102` n `6`; index avg `-0.01` n `27`; metal avg `0.0876` n `21`; unknown avg `0.3312` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
