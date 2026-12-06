# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T08:07:31.571830+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0258` n `13`; crypto_alt avg `0.03` n `240`; crypto_major avg `-0.0674` n `8`; equity avg `-0.0092` n `169`; fx avg `-0.003` n `6`; index avg `0.0004` n `27`; metal avg `0.0002` n `21`; unknown avg `1.9343` n `1229`
- 1h: commodity avg `0.0221` n `13`; crypto_alt avg `0.4259` n `240`; crypto_major avg `0.937` n `8`; equity avg `0.1223` n `169`; fx avg `-0.0012` n `6`; index avg `0.0105` n `27`; metal avg `0.0197` n `21`; unknown avg `161.9459` n `1235`
- 4h: commodity avg `0.0058` n `13`; crypto_alt avg `0.1784` n `240`; crypto_major avg `0.0255` n `8`; equity avg `-0.0648` n `169`; fx avg `0.0026` n `6`; index avg `-0.0127` n `27`; metal avg `0.0112` n `21`; unknown avg `6.3877` n `1193`
- 24h: commodity avg `0.0851` n `13`; crypto_alt avg `0.2626` n `240`; crypto_major avg `0.2003` n `8`; equity avg `-0.0578` n `169`; fx avg `0.0568` n `6`; index avg `-0.0841` n `27`; metal avg `0.0205` n `21`; unknown avg `671.6365` n `1061`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
