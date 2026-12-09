# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T04:37:30.364564+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.16` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `-0.0911` n `240`; crypto_major avg `0.0527` n `8`; equity avg `0.0564` n `169`; fx avg `-0.0029` n `6`; index avg `-0.0009` n `27`; metal avg `0.0148` n `21`; unknown avg `0.0574` n `1274`
- 1h: commodity avg `-0.0293` n `13`; crypto_alt avg `0.2665` n `240`; crypto_major avg `0.6481` n `8`; equity avg `-0.0673` n `169`; fx avg `0.029` n `6`; index avg `-0.0219` n `27`; metal avg `0.077` n `21`; unknown avg `1.2238` n `1244`
- 4h: commodity avg `-0.0622` n `13`; crypto_alt avg `-0.97` n `240`; crypto_major avg `-0.458` n `8`; equity avg `-0.8587` n `169`; fx avg `-0.0459` n `6`; index avg `-0.0582` n `27`; metal avg `0.1566` n `21`; unknown avg `3.5553` n `1246`
- 24h: commodity avg `0.1548` n `13`; crypto_alt avg `-0.7701` n `240`; crypto_major avg `-0.2752` n `8`; equity avg `-1.9184` n `169`; fx avg `0.0867` n `6`; index avg `-0.0888` n `27`; metal avg `-0.1574` n `21`; unknown avg `1.5014` n `1078`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
