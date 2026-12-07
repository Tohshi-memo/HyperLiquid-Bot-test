# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T10:07:26.070146+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0329` n `13`; crypto_alt avg `-0.1762` n `240`; crypto_major avg `-0.4138` n `8`; equity avg `-0.3794` n `169`; fx avg `-0.0077` n `6`; index avg `-0.0375` n `27`; metal avg `0.0283` n `21`; unknown avg `-0.1416` n `1252`
- 1h: commodity avg `-0.1676` n `13`; crypto_alt avg `-0.3367` n `240`; crypto_major avg `-0.6907` n `8`; equity avg `-0.3284` n `169`; fx avg `-0.023` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0865` n `21`; unknown avg `4.1224` n `1256`
- 4h: commodity avg `-0.1896` n `13`; crypto_alt avg `0.755` n `240`; crypto_major avg `0.7439` n `8`; equity avg `0.2232` n `169`; fx avg `-0.0042` n `6`; index avg `0.0539` n `27`; metal avg `0.0412` n `21`; unknown avg `187.3698` n `1076`
- 24h: commodity avg `0.0137` n `13`; crypto_alt avg `4.1944` n `240`; crypto_major avg `4.7022` n `8`; equity avg `-0.3722` n `169`; fx avg `-0.0952` n `6`; index avg `0.0486` n `27`; metal avg `0.0421` n `21`; unknown avg `1.7155` n `1023`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
