# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T08:07:34.795912+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0276` n `13`; crypto_alt avg `0.0151` n `240`; crypto_major avg `-0.0685` n `8`; equity avg `0.0738` n `170`; fx avg `-0.0287` n `6`; index avg `0.0002` n `27`; metal avg `-0.1117` n `21`; unknown avg `0.0796` n `1179`
- 1h: commodity avg `0.0799` n `13`; crypto_alt avg `-0.1724` n `240`; crypto_major avg `-0.0146` n `8`; equity avg `0.0721` n `170`; fx avg `-0.0268` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0929` n `21`; unknown avg `0.0429` n `1177`
- 4h: commodity avg `-0.2327` n `13`; crypto_alt avg `-0.2676` n `240`; crypto_major avg `0.3595` n `8`; equity avg `0.6389` n `170`; fx avg `-0.0617` n `6`; index avg `0.0475` n `27`; metal avg `-0.1545` n `21`; unknown avg `0.0439` n `1153`
- 24h: commodity avg `-0.1479` n `13`; crypto_alt avg `-2.3576` n `240`; crypto_major avg `-1.1774` n `8`; equity avg `1.1453` n `170`; fx avg `-0.1636` n `6`; index avg `0.0789` n `27`; metal avg `-0.0526` n `21`; unknown avg `0.6215` n `946`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
