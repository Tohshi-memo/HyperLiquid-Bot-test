# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T06:07:31.904826+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `0.1599` n `240`; crypto_major avg `0.2494` n `8`; equity avg `0.0328` n `170`; fx avg `0.0043` n `6`; index avg `0.0025` n `27`; metal avg `0.0049` n `21`; unknown avg `0.2042` n `1244`
- 1h: commodity avg `-0.0016` n `13`; crypto_alt avg `0.025` n `240`; crypto_major avg `0.1043` n `8`; equity avg `0.0393` n `170`; fx avg `0.0129` n `6`; index avg `0.0043` n `27`; metal avg `0.0093` n `21`; unknown avg `-0.0182` n `1244`
- 4h: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.0932` n `240`; crypto_major avg `-0.4827` n `8`; equity avg `-0.0965` n `170`; fx avg `-0.0291` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0155` n `21`; unknown avg `0.2777` n `1232`
- 24h: commodity avg `0.0307` n `13`; crypto_alt avg `-0.6651` n `240`; crypto_major avg `-0.7788` n `8`; equity avg `-0.2938` n `170`; fx avg `-0.0295` n `6`; index avg `-0.0218` n `27`; metal avg `-0.0366` n `21`; unknown avg `5.0271` n `922`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
