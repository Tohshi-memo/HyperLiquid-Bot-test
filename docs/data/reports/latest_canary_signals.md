# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T11:22:28.033952+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `0.0305` n `240`; crypto_major avg `0.034` n `8`; equity avg `0.0166` n `169`; fx avg `-0.0012` n `6`; index avg `0.0031` n `27`; metal avg `0.0049` n `21`; unknown avg `-0.0794` n `1277`
- 1h: commodity avg `-0.046` n `13`; crypto_alt avg `-0.0634` n `240`; crypto_major avg `0.0623` n `8`; equity avg `0.0318` n `169`; fx avg `-0.0027` n `6`; index avg `0.0044` n `27`; metal avg `0.0009` n `21`; unknown avg `-0.207` n `1265`
- 4h: commodity avg `0.0656` n `13`; crypto_alt avg `-0.3331` n `240`; crypto_major avg `-0.047` n `8`; equity avg `-0.0033` n `169`; fx avg `-0.0124` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0235` n `21`; unknown avg `0.2025` n `1223`
- 24h: commodity avg `-0.7258` n `13`; crypto_alt avg `-0.1948` n `240`; crypto_major avg `0.9831` n `8`; equity avg `0.4161` n `169`; fx avg `-0.122` n `6`; index avg `0.1168` n `27`; metal avg `-0.0396` n `21`; unknown avg `3.4834` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1684`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
