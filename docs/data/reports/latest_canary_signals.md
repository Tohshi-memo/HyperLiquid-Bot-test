# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T10:37:31.228326+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1032` n `13`; crypto_alt avg `0.0654` n `240`; crypto_major avg `-0.0785` n `8`; equity avg `-0.0655` n `169`; fx avg `0.0051` n `6`; index avg `-0.0095` n `27`; metal avg `0.0621` n `21`; unknown avg `0.0141` n `1275`
- 1h: commodity avg `-0.1176` n `13`; crypto_alt avg `0.6452` n `240`; crypto_major avg `0.3354` n `8`; equity avg `1.2531` n `169`; fx avg `0.0183` n `6`; index avg `0.135` n `27`; metal avg `0.1468` n `21`; unknown avg `1.9198` n `1257`
- 4h: commodity avg `-0.2932` n `13`; crypto_alt avg `0.4104` n `240`; crypto_major avg `-0.021` n `8`; equity avg `1.4265` n `169`; fx avg `0.0779` n `6`; index avg `0.1454` n `27`; metal avg `0.5442` n `21`; unknown avg `10.5668` n `1064`
- 24h: commodity avg `-0.5403` n `13`; crypto_alt avg `-1.4402` n `240`; crypto_major avg `-2.1329` n `8`; equity avg `-2.5999` n `169`; fx avg `-0.1009` n `6`; index avg `-0.4277` n `27`; metal avg `-0.5573` n `21`; unknown avg `0.1028` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1545`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
