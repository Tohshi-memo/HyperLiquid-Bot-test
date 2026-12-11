# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T08:52:36.880170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0482` n `13`; crypto_alt avg `-0.2656` n `240`; crypto_major avg `-0.5883` n `8`; equity avg `-0.1424` n `169`; fx avg `-0.013` n `6`; index avg `-0.0221` n `27`; metal avg `0.0011` n `21`; unknown avg `0.0713` n `1244`
- 1h: commodity avg `0.0043` n `13`; crypto_alt avg `0.424` n `240`; crypto_major avg `0.4184` n `8`; equity avg `-0.0176` n `169`; fx avg `0.0097` n `6`; index avg `0.0188` n `27`; metal avg `0.1061` n `21`; unknown avg `2.3083` n `1170`
- 4h: commodity avg `-0.34` n `13`; crypto_alt avg `-0.7067` n `240`; crypto_major avg `-0.7782` n `8`; equity avg `-0.0905` n `169`; fx avg `0.0209` n `6`; index avg `-0.0314` n `27`; metal avg `0.456` n `21`; unknown avg `583.6545` n `1052`
- 24h: commodity avg `-0.2765` n `13`; crypto_alt avg `-2.7183` n `240`; crypto_major avg `-2.5255` n `8`; equity avg `-3.6227` n `169`; fx avg `-0.0818` n `6`; index avg `-0.5236` n `27`; metal avg `-0.6321` n `21`; unknown avg `7.7618` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1388`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
