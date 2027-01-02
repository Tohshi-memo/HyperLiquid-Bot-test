# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T08:22:28.792355+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.98` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.03` n `13`; crypto_alt avg `-0.0524` n `240`; crypto_major avg `-0.0704` n `8`; equity avg `0.0262` n `212`; fx avg `-0.0057` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.2789` n `1537`
- 1h: commodity avg `0.1048` n `13`; crypto_alt avg `-0.2822` n `240`; crypto_major avg `-0.3671` n `8`; equity avg `-0.1654` n `212`; fx avg `-0.0018` n `6`; index avg `-0.0253` n `27`; metal avg `-0.0071` n `21`; unknown avg `4.7058` n `1363`
- 4h: commodity avg `0.4781` n `13`; crypto_alt avg `-0.5284` n `240`; crypto_major avg `-0.79` n `8`; equity avg `-1.0199` n `212`; fx avg `0.0055` n `6`; index avg `-0.1175` n `27`; metal avg `-0.0206` n `21`; unknown avg `3.9346` n `1337`
- 24h: commodity avg `1.7629` n `13`; crypto_alt avg `-4.3781` n `240`; crypto_major avg `-4.0148` n `8`; equity avg `-2.2251` n `212`; fx avg `-0.0234` n `6`; index avg `-0.3185` n `27`; metal avg `-0.2049` n `21`; unknown avg `1.7318` n `1041`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2344`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1517`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
