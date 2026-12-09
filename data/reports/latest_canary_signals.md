# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T07:52:37.955035+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.87` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.563` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0436` n `13`; crypto_alt avg `0.1026` n `240`; crypto_major avg `0.0883` n `8`; equity avg `0.022` n `169`; fx avg `0.0209` n `6`; index avg `0.0008` n `27`; metal avg `0.0665` n `21`; unknown avg `0.0521` n `1274`
- 1h: commodity avg `0.0967` n `13`; crypto_alt avg `0.8545` n `240`; crypto_major avg `1.3915` n `8`; equity avg `0.4728` n `169`; fx avg `0.0398` n `6`; index avg `0.0464` n `27`; metal avg `0.2485` n `21`; unknown avg `67.9494` n `1260`
- 4h: commodity avg `0.0043` n `13`; crypto_alt avg `0.6659` n `240`; crypto_major avg `1.6861` n `8`; equity avg `0.3209` n `169`; fx avg `0.0755` n `6`; index avg `0.0097` n `27`; metal avg `0.1231` n `21`; unknown avg `2.4805` n `1216`
- 24h: commodity avg `-0.0879` n `13`; crypto_alt avg `-0.9081` n `240`; crypto_major avg `0.759` n `8`; equity avg `-2.045` n `169`; fx avg `0.0948` n `6`; index avg `-0.1302` n `27`; metal avg `-0.0856` n `21`; unknown avg `47.6045` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
