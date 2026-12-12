# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T05:07:28.928611+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0118` n `13`; crypto_alt avg `0.0328` n `240`; crypto_major avg `-0.028` n `8`; equity avg `-0.0489` n `169`; fx avg `-0.0058` n `6`; index avg `-0.004` n `27`; metal avg `0.0058` n `21`; unknown avg `0.0286` n `1261`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.0456` n `240`; crypto_major avg `0.2213` n `8`; equity avg `-0.0332` n `169`; fx avg `-0.001` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0107` n `21`; unknown avg `-0.0482` n `1255`
- 4h: commodity avg `-0.1047` n `13`; crypto_alt avg `0.2589` n `240`; crypto_major avg `0.3907` n `8`; equity avg `-0.0348` n `169`; fx avg `0.0026` n `6`; index avg `-0.0244` n `27`; metal avg `-0.0275` n `21`; unknown avg `-0.2728` n `1241`
- 24h: commodity avg `-1.034` n `13`; crypto_alt avg `1.156` n `240`; crypto_major avg `0.808` n `8`; equity avg `2.0973` n `169`; fx avg `-0.095` n `6`; index avg `0.2739` n `27`; metal avg `0.6366` n `21`; unknown avg `479.6477` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
