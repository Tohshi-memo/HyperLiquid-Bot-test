# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T18:37:27.253289+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.055` n `13`; crypto_alt avg `-0.179` n `240`; crypto_major avg `0.1474` n `8`; equity avg `-0.0295` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0251` n `21`; unknown avg `19.0605` n `1273`
- 1h: commodity avg `-0.022` n `13`; crypto_alt avg `0.5406` n `240`; crypto_major avg `1.1633` n `8`; equity avg `0.1552` n `169`; fx avg `-0.0` n `6`; index avg `0.0163` n `27`; metal avg `-0.0018` n `21`; unknown avg `1.9354` n `1259`
- 4h: commodity avg `0.0675` n `13`; crypto_alt avg `-0.3879` n `240`; crypto_major avg `0.3274` n `8`; equity avg `-0.2594` n `169`; fx avg `0.0172` n `6`; index avg `-0.0476` n `27`; metal avg `-0.1862` n `21`; unknown avg `2.4812` n `1238`
- 24h: commodity avg `-0.0966` n `13`; crypto_alt avg `0.7583` n `240`; crypto_major avg `-0.358` n `8`; equity avg `4.0449` n `169`; fx avg `0.1273` n `6`; index avg `0.0826` n `27`; metal avg `-0.0951` n `21`; unknown avg `10.2778` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1346`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
