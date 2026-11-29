# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T13:07:30.387374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0399` n `13`; crypto_alt avg `0.3589` n `239`; crypto_major avg `0.2101` n `8`; equity avg `-0.0121` n `168`; fx avg `-0.0019` n `6`; index avg `0.0014` n `27`; metal avg `-0.0061` n `20`; unknown avg `1.6752` n `1253`
- 1h: commodity avg `-0.0762` n `13`; crypto_alt avg `0.2914` n `239`; crypto_major avg `0.038` n `8`; equity avg `0.0661` n `168`; fx avg `0.0044` n `6`; index avg `0.0116` n `27`; metal avg `-0.0216` n `20`; unknown avg `1.2886` n `1260`
- 4h: commodity avg `-0.0517` n `13`; crypto_alt avg `0.6239` n `239`; crypto_major avg `0.6803` n `8`; equity avg `0.5173` n `168`; fx avg `-0.0018` n `6`; index avg `0.0628` n `27`; metal avg `-0.0042` n `20`; unknown avg `284.9345` n `1164`
- 24h: commodity avg `0.0149` n `13`; crypto_alt avg `-1.6888` n `239`; crypto_major avg `-0.4365` n `8`; equity avg `0.8549` n `168`; fx avg `0.0174` n `6`; index avg `0.1249` n `27`; metal avg `-0.0658` n `20`; unknown avg `47.3755` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
