# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T21:07:27.688833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `0.104` n `240`; crypto_major avg `0.0814` n `8`; equity avg `-0.0577` n `169`; fx avg `0.0006` n `6`; index avg `0.0021` n `27`; metal avg `-0.0102` n `21`; unknown avg `0.8256` n `1212`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `0.0258` n `240`; crypto_major avg `-0.289` n `8`; equity avg `0.1883` n `169`; fx avg `0.0016` n `6`; index avg `-0.0015` n `27`; metal avg `0.0386` n `21`; unknown avg `0.8394` n `1204`
- 4h: commodity avg `-0.2831` n `13`; crypto_alt avg `0.8102` n `240`; crypto_major avg `-0.0583` n `8`; equity avg `-0.1151` n `169`; fx avg `0.0012` n `6`; index avg `-0.0246` n `27`; metal avg `0.1306` n `21`; unknown avg `4.582` n `1200`
- 24h: commodity avg `-0.8979` n `13`; crypto_alt avg `0.4986` n `240`; crypto_major avg `-1.1152` n `8`; equity avg `-3.515` n `169`; fx avg `-0.0685` n `6`; index avg `-0.2645` n `27`; metal avg `-0.3109` n `21`; unknown avg `411.718` n `1013`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
