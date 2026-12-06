# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T20:22:26.888517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `0.0446` n `240`; crypto_major avg `-0.1137` n `8`; equity avg `-0.1237` n `169`; fx avg `-0.0058` n `6`; index avg `-0.0072` n `27`; metal avg `-0.0261` n `21`; unknown avg `1.5706` n `1259`
- 1h: commodity avg `-0.0159` n `13`; crypto_alt avg `0.5925` n `240`; crypto_major avg `0.7555` n `8`; equity avg `0.0988` n `169`; fx avg `0.0004` n `6`; index avg `0.0151` n `27`; metal avg `0.0008` n `21`; unknown avg `20.0538` n `1229`
- 4h: commodity avg `-0.0588` n `13`; crypto_alt avg `-0.8379` n `240`; crypto_major avg `-0.4695` n `8`; equity avg `0.2313` n `169`; fx avg `0.0224` n `6`; index avg `0.0008` n `27`; metal avg `0.0158` n `21`; unknown avg `58.7274` n `1193`
- 24h: commodity avg `0.0926` n `13`; crypto_alt avg `5.5978` n `240`; crypto_major avg `7.4017` n `8`; equity avg `2.0337` n `169`; fx avg `0.0694` n `6`; index avg `0.1501` n `27`; metal avg `0.1736` n `21`; unknown avg `30.8101` n `1063`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
