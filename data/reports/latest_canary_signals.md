# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T11:37:26.486785+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0576` n `13`; crypto_alt avg `0.0616` n `240`; crypto_major avg `0.0432` n `8`; equity avg `0.0982` n `169`; fx avg `-0.0037` n `6`; index avg `0.0146` n `27`; metal avg `0.0877` n `21`; unknown avg `3.0374` n `1277`
- 1h: commodity avg `0.0129` n `13`; crypto_alt avg `0.1043` n `240`; crypto_major avg `0.0208` n `8`; equity avg `0.4386` n `169`; fx avg `-0.0318` n `6`; index avg `0.0451` n `27`; metal avg `0.1877` n `21`; unknown avg `1.1611` n `1263`
- 4h: commodity avg `0.0719` n `13`; crypto_alt avg `-0.6785` n `240`; crypto_major avg `-0.9813` n `8`; equity avg `-0.404` n `169`; fx avg `0.0311` n `6`; index avg `-0.0478` n `27`; metal avg `-0.1851` n `21`; unknown avg `48.545` n `1063`
- 24h: commodity avg `0.2415` n `13`; crypto_alt avg `-0.369` n `240`; crypto_major avg `-0.6858` n `8`; equity avg `-0.5872` n `169`; fx avg `0.0012` n `6`; index avg `-0.0459` n `27`; metal avg `-0.5039` n `21`; unknown avg `0.2978` n `990`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1681`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
