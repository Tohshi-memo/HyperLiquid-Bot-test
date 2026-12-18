# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T19:22:38.708356+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0284` n `13`; crypto_alt avg `-0.1096` n `240`; crypto_major avg `-0.2435` n `8`; equity avg `-0.0972` n `170`; fx avg `0.0137` n `6`; index avg `-0.0153` n `27`; metal avg `-0.0454` n `21`; unknown avg `-0.0449` n `1281`
- 1h: commodity avg `-0.1066` n `13`; crypto_alt avg `-0.0774` n `240`; crypto_major avg `-0.1079` n `8`; equity avg `-0.0473` n `170`; fx avg `0.0238` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0654` n `21`; unknown avg `0.5654` n `1261`
- 4h: commodity avg `-0.1756` n `13`; crypto_alt avg `1.4568` n `240`; crypto_major avg `1.597` n `8`; equity avg `1.1321` n `170`; fx avg `-0.0156` n `6`; index avg `0.147` n `27`; metal avg `0.1281` n `21`; unknown avg `30.0587` n `1247`
- 24h: commodity avg `-0.0467` n `13`; crypto_alt avg `0.1178` n `240`; crypto_major avg `-0.2979` n `8`; equity avg `0.7605` n `170`; fx avg `-0.0127` n `6`; index avg `0.0782` n `27`; metal avg `-0.3274` n `21`; unknown avg `-1.7088` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
