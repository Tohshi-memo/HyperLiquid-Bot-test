# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T02:07:27.684467+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0195` n `13`; crypto_alt avg `0.127` n `240`; crypto_major avg `0.1129` n `8`; equity avg `0.3417` n `168`; fx avg `-0.0089` n `6`; index avg `0.0544` n `27`; metal avg `0.1849` n `21`; unknown avg `160.4428` n `1247`
- 1h: commodity avg `-0.0675` n `13`; crypto_alt avg `0.4249` n `240`; crypto_major avg `0.3784` n `8`; equity avg `1.0362` n `168`; fx avg `-0.0317` n `6`; index avg `0.117` n `27`; metal avg `0.3466` n `21`; unknown avg `159.5546` n `1255`
- 4h: commodity avg `-0.0738` n `13`; crypto_alt avg `-0.1106` n `240`; crypto_major avg `-0.3187` n `8`; equity avg `1.0774` n `168`; fx avg `-0.089` n `6`; index avg `0.1394` n `27`; metal avg `0.2097` n `21`; unknown avg `0.483` n `1167`
- 24h: commodity avg `0.0055` n `13`; crypto_alt avg `0.283` n `240`; crypto_major avg `-0.7965` n `8`; equity avg `1.3397` n `168`; fx avg `-0.1276` n `6`; index avg `0.0576` n `27`; metal avg `1.2915` n `21`; unknown avg `231.6566` n `986`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0433`, n `668`, weak_sample_signal
