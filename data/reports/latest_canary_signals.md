# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T00:52:24.474026+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.92` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `-0.0492` n `240`; crypto_major avg `0.0831` n `8`; equity avg `0.0009` n `169`; fx avg `-0.0107` n `6`; index avg `0.0058` n `27`; metal avg `0.0562` n `21`; unknown avg `-0.0824` n `1272`
- 1h: commodity avg `-0.0155` n `13`; crypto_alt avg `0.1772` n `240`; crypto_major avg `0.2823` n `8`; equity avg `0.3531` n `169`; fx avg `0.0789` n `6`; index avg `0.0389` n `27`; metal avg `0.1621` n `21`; unknown avg `0.7978` n `1244`
- 4h: commodity avg `-0.0798` n `13`; crypto_alt avg `-0.1978` n `240`; crypto_major avg `-0.092` n `8`; equity avg `-0.4065` n `169`; fx avg `0.0557` n `6`; index avg `-0.0482` n `27`; metal avg `0.0375` n `21`; unknown avg `45.8479` n `1158`
- 24h: commodity avg `0.2494` n `13`; crypto_alt avg `1.184` n `240`; crypto_major avg `1.0309` n `8`; equity avg `0.2906` n `169`; fx avg `0.2119` n `6`; index avg `0.1007` n `27`; metal avg `-0.0618` n `21`; unknown avg `0.6991` n `1078`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
