# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T21:22:36.425266+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.023` n `13`; crypto_alt avg `-0.2067` n `240`; crypto_major avg `-0.5194` n `8`; equity avg `-0.5337` n `170`; fx avg `-0.006` n `6`; index avg `-0.0484` n `27`; metal avg `0.0032` n `21`; unknown avg `0.6296` n `1279`
- 1h: commodity avg `0.0144` n `13`; crypto_alt avg `-0.0772` n `240`; crypto_major avg `-0.4235` n `8`; equity avg `-0.7824` n `170`; fx avg `-0.0051` n `6`; index avg `-0.0644` n `27`; metal avg `-0.0544` n `21`; unknown avg `5.2361` n `1233`
- 4h: commodity avg `-0.0247` n `13`; crypto_alt avg `-0.1587` n `240`; crypto_major avg `-0.7172` n `8`; equity avg `-0.1922` n `170`; fx avg `0.0185` n `6`; index avg `0.0254` n `27`; metal avg `0.0625` n `21`; unknown avg `263.7576` n `1218`
- 24h: commodity avg `0.2855` n `13`; crypto_alt avg `6.0846` n `240`; crypto_major avg `5.6628` n `8`; equity avg `4.3915` n `170`; fx avg `-0.1202` n `6`; index avg `0.4432` n `27`; metal avg `0.7287` n `21`; unknown avg `286.8262` n `1120`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1835`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1783`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
