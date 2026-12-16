# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T19:52:50.060059+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0816` n `13`; crypto_alt avg `0.2005` n `240`; crypto_major avg `0.3707` n `8`; equity avg `0.1255` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0025` n `27`; metal avg `0.0083` n `21`; unknown avg `-0.1265` n `1280`
- 1h: commodity avg `0.0569` n `13`; crypto_alt avg `0.0029` n `240`; crypto_major avg `0.3638` n `8`; equity avg `0.2663` n `170`; fx avg `-0.0007` n `6`; index avg `0.0198` n `27`; metal avg `0.0734` n `21`; unknown avg `-0.236` n `1266`
- 4h: commodity avg `0.1672` n `13`; crypto_alt avg `0.4776` n `240`; crypto_major avg `1.3983` n `8`; equity avg `1.5147` n `170`; fx avg `-0.0302` n `6`; index avg `0.2098` n `27`; metal avg `0.1839` n `21`; unknown avg `1.5018` n `1254`
- 24h: commodity avg `0.8727` n `13`; crypto_alt avg `-1.2282` n `240`; crypto_major avg `-2.9445` n `8`; equity avg `2.1342` n `170`; fx avg `-0.0555` n `6`; index avg `0.1921` n `27`; metal avg `-0.5171` n `21`; unknown avg `1.0448` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.3024`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.2782`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.2258`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.2088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1523`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
