# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T21:22:31.095457+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `0.0908` n `240`; crypto_major avg `0.0268` n `8`; equity avg `0.0008` n `198`; fx avg `0.0142` n `6`; index avg `0.0021` n `27`; metal avg `-0.0015` n `21`; unknown avg `-0.185` n `1372`
- 1h: commodity avg `0.0187` n `13`; crypto_alt avg `0.2057` n `240`; crypto_major avg `0.1247` n `8`; equity avg `0.0161` n `198`; fx avg `0.0139` n `6`; index avg `0.0047` n `27`; metal avg `-0.0026` n `21`; unknown avg `6.4529` n `1204`
- 4h: commodity avg `-0.0373` n `13`; crypto_alt avg `0.2057` n `240`; crypto_major avg `0.0787` n `8`; equity avg `0.0128` n `198`; fx avg `0.0012` n `6`; index avg `0.011` n `27`; metal avg `-0.0098` n `21`; unknown avg `9.3951` n `1190`
- 24h: commodity avg `0.1136` n `13`; crypto_alt avg `0.6844` n `240`; crypto_major avg `1.3222` n `8`; equity avg `-0.1298` n `198`; fx avg `-0.0208` n `6`; index avg `-0.0407` n `27`; metal avg `0.0957` n `21`; unknown avg `13.6087` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
