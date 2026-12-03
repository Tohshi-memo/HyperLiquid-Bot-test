# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T02:52:28.695917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0237` n `13`; crypto_alt avg `0.2215` n `240`; crypto_major avg `0.1243` n `8`; equity avg `0.2826` n `168`; fx avg `-0.0151` n `6`; index avg `0.0268` n `27`; metal avg `0.1585` n `21`; unknown avg `3.6281` n `1267`
- 1h: commodity avg `-0.1136` n `13`; crypto_alt avg `0.1589` n `240`; crypto_major avg `-0.2079` n `8`; equity avg `0.2548` n `168`; fx avg `-0.0531` n `6`; index avg `0.058` n `27`; metal avg `0.3242` n `21`; unknown avg `159.3883` n `1255`
- 4h: commodity avg `-0.1763` n `13`; crypto_alt avg `-0.0396` n `240`; crypto_major avg `-0.4499` n `8`; equity avg `1.0247` n `168`; fx avg `-0.1505` n `6`; index avg `0.148` n `27`; metal avg `0.346` n `21`; unknown avg `386.5999` n `1193`
- 24h: commodity avg `-0.0762` n `13`; crypto_alt avg `0.219` n `240`; crypto_major avg `-1.3349` n `8`; equity avg `2.0709` n `168`; fx avg `-0.1659` n `6`; index avg `0.1461` n `27`; metal avg `1.3957` n `21`; unknown avg `231.7108` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0597`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0486`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
