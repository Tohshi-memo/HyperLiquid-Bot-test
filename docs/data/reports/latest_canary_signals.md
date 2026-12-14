# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T02:07:40.526890+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0509` n `13`; crypto_alt avg `-0.2915` n `240`; crypto_major avg `-0.3313` n `8`; equity avg `-0.3199` n `169`; fx avg `0.0063` n `6`; index avg `-0.0314` n `27`; metal avg `-0.0804` n `21`; unknown avg `2.585` n `1261`
- 1h: commodity avg `-0.0691` n `13`; crypto_alt avg `-0.4082` n `240`; crypto_major avg `-0.9225` n `8`; equity avg `-1.1963` n `169`; fx avg `-0.0248` n `6`; index avg `-0.1143` n `27`; metal avg `-0.3863` n `21`; unknown avg `3.8817` n `1253`
- 4h: commodity avg `0.0447` n `13`; crypto_alt avg `-0.1826` n `240`; crypto_major avg `-0.7972` n `8`; equity avg `-0.8449` n `169`; fx avg `-0.0982` n `6`; index avg `-0.0449` n `27`; metal avg `-0.308` n `21`; unknown avg `0.2429` n `1209`
- 24h: commodity avg `0.1088` n `13`; crypto_alt avg `-0.5339` n `240`; crypto_major avg `-0.3602` n `8`; equity avg `-0.7216` n `169`; fx avg `-0.0848` n `6`; index avg `-0.0229` n `27`; metal avg `-0.2911` n `21`; unknown avg `0.726` n `1038`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1549`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.145`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1313`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
