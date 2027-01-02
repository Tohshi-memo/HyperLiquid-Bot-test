# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T08:52:26.173763+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.94` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1664` n `13`; crypto_alt avg `0.0484` n `240`; crypto_major avg `0.0247` n `8`; equity avg `-0.1053` n `212`; fx avg `-0.0059` n `6`; index avg `-0.0102` n `27`; metal avg `-0.0071` n `21`; unknown avg `0.4488` n `1545`
- 1h: commodity avg `0.3417` n `13`; crypto_alt avg `0.1379` n `240`; crypto_major avg `0.0665` n `8`; equity avg `-0.1522` n `212`; fx avg `-0.0148` n `6`; index avg `-0.0377` n `27`; metal avg `-0.0198` n `21`; unknown avg `5.878` n `1361`
- 4h: commodity avg `0.7165` n `13`; crypto_alt avg `-0.3602` n `240`; crypto_major avg `-0.5228` n `8`; equity avg `-0.7953` n `212`; fx avg `-0.002` n `6`; index avg `-0.1361` n `27`; metal avg `-0.0307` n `21`; unknown avg `3.2533` n `1335`
- 24h: commodity avg `2.029` n `13`; crypto_alt avg `-4.3083` n `240`; crypto_major avg `-4.0413` n `8`; equity avg `-2.3782` n `212`; fx avg `-0.0322` n `6`; index avg `-0.3426` n `27`; metal avg `-0.2373` n `21`; unknown avg `1.9395` n `1041`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2484`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1521`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1512`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1505`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
