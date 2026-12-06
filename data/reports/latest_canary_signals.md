# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T19:52:31.298603+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.3785` n `240`; crypto_major avg `0.778` n `8`; equity avg `0.1999` n `169`; fx avg `-0.0004` n `6`; index avg `0.02` n `27`; metal avg `0.0165` n `21`; unknown avg `0.3508` n `1261`
- 1h: commodity avg `-0.007` n `13`; crypto_alt avg `0.3618` n `240`; crypto_major avg `0.7669` n `8`; equity avg `0.1392` n `169`; fx avg `0.0174` n `6`; index avg `0.0081` n `27`; metal avg `0.0349` n `21`; unknown avg `204.8371` n `1237`
- 4h: commodity avg `-0.0341` n `13`; crypto_alt avg `-0.2728` n `240`; crypto_major avg `0.5785` n `8`; equity avg `0.5096` n `169`; fx avg `0.0232` n `6`; index avg `0.0578` n `27`; metal avg `0.0655` n `21`; unknown avg `43.7158` n `1191`
- 24h: commodity avg `0.1276` n `13`; crypto_alt avg `6.6411` n `240`; crypto_major avg `8.4202` n `8`; equity avg `2.3803` n `169`; fx avg `0.0697` n `6`; index avg `0.1764` n `27`; metal avg `0.2088` n `21`; unknown avg `31.3384` n `1061`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
