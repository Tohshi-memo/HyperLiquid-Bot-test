# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T04:22:32.795337+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0555` n `13`; crypto_alt avg `0.2673` n `240`; crypto_major avg `0.3705` n `8`; equity avg `0.0836` n `206`; fx avg `-0.0141` n `6`; index avg `0.0182` n `27`; metal avg `-0.0033` n `21`; unknown avg `2.7977` n `1504`
- 1h: commodity avg `-0.1122` n `13`; crypto_alt avg `-0.1963` n `240`; crypto_major avg `-0.2789` n `8`; equity avg `-0.2167` n `206`; fx avg `-0.0346` n `6`; index avg `0.0037` n `27`; metal avg `-0.0923` n `21`; unknown avg `0.7546` n `1460`
- 4h: commodity avg `-0.1828` n `13`; crypto_alt avg `0.0231` n `240`; crypto_major avg `-0.11` n `8`; equity avg `0.1925` n `206`; fx avg `-0.0118` n `6`; index avg `0.0732` n `27`; metal avg `-0.0413` n `21`; unknown avg `376.4853` n `1462`
- 24h: commodity avg `-0.6678` n `13`; crypto_alt avg `-1.0559` n `240`; crypto_major avg `-2.6194` n `8`; equity avg `-1.4976` n `206`; fx avg `-0.1121` n `6`; index avg `-0.0559` n `27`; metal avg `-0.6008` n `21`; unknown avg `3.7307` n `1090`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
