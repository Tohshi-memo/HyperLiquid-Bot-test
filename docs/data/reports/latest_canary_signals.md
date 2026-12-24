# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T01:07:42.025436+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0201` n `13`; crypto_alt avg `0.0763` n `240`; crypto_major avg `0.1751` n `8`; equity avg `-0.1302` n `196`; fx avg `0.022` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0155` n `21`; unknown avg `1.2571` n `1350`
- 1h: commodity avg `-0.0147` n `13`; crypto_alt avg `-0.2773` n `240`; crypto_major avg `-0.0902` n `8`; equity avg `-0.5387` n `196`; fx avg `0.0421` n `6`; index avg `-0.0774` n `27`; metal avg `-0.0911` n `21`; unknown avg `1.6371` n `1350`
- 4h: commodity avg `-0.081` n `13`; crypto_alt avg `0.0312` n `240`; crypto_major avg `0.2247` n `8`; equity avg `-0.4712` n `196`; fx avg `-0.0063` n `6`; index avg `-0.0702` n `27`; metal avg `-0.0918` n `21`; unknown avg `189.1699` n `1318`
- 24h: commodity avg `-0.7246` n `13`; crypto_alt avg `0.4809` n `240`; crypto_major avg `0.0721` n `8`; equity avg `0.908` n `196`; fx avg `-0.0281` n `6`; index avg `0.0438` n `27`; metal avg `0.2344` n `21`; unknown avg `1.5144` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
