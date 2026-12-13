# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T01:52:29.913743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0155` n `13`; crypto_alt avg `-0.1173` n `240`; crypto_major avg `0.0649` n `8`; equity avg `0.0107` n `169`; fx avg `0.0037` n `6`; index avg `-0.0006` n `27`; metal avg `-0.004` n `21`; unknown avg `-0.0305` n `1278`
- 1h: commodity avg `0.0198` n `13`; crypto_alt avg `-0.2819` n `240`; crypto_major avg `0.0654` n `8`; equity avg `0.0129` n `169`; fx avg `0.0037` n `6`; index avg `0.0147` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.0841` n `1262`
- 4h: commodity avg `-0.0051` n `13`; crypto_alt avg `0.0072` n `240`; crypto_major avg `-0.1215` n `8`; equity avg `-0.0505` n `169`; fx avg `0.0077` n `6`; index avg `0.0004` n `27`; metal avg `-0.0162` n `21`; unknown avg `1.7261` n `1234`
- 24h: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.0728` n `240`; crypto_major avg `0.3831` n `8`; equity avg `0.2284` n `169`; fx avg `0.029` n `6`; index avg `-0.0014` n `27`; metal avg `0.0187` n `21`; unknown avg `110.3076` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
