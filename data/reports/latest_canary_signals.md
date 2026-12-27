# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T03:22:34.330511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0033` n `13`; crypto_alt avg `-0.0358` n `240`; crypto_major avg `0.0745` n `8`; equity avg `0.0154` n `206`; fx avg `-0.0016` n `6`; index avg `-0.0001` n `27`; metal avg `0.0007` n `21`; unknown avg `1.3973` n `1371`
- 1h: commodity avg `-0.0087` n `13`; crypto_alt avg `0.17` n `240`; crypto_major avg `0.1522` n `8`; equity avg `0.0295` n `206`; fx avg `-0.0101` n `6`; index avg `-0.0025` n `27`; metal avg `0.0081` n `21`; unknown avg `1.0426` n `1349`
- 4h: commodity avg `-0.0652` n `13`; crypto_alt avg `-0.3252` n `240`; crypto_major avg `-0.1576` n `8`; equity avg `-0.021` n `206`; fx avg `-0.0447` n `6`; index avg `-0.004` n `27`; metal avg `0.0145` n `21`; unknown avg `-0.0897` n `1319`
- 24h: commodity avg `-0.0612` n `13`; crypto_alt avg `-1.2384` n `240`; crypto_major avg `-0.5462` n `8`; equity avg `0.5037` n `203`; fx avg `-0.0406` n `6`; index avg `-0.0144` n `27`; metal avg `0.0351` n `21`; unknown avg `101.5878` n `1077`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
