# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T03:22:42.372502+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0104` n `13`; crypto_alt avg `0.0138` n `240`; crypto_major avg `0.1118` n `8`; equity avg `0.0843` n `168`; fx avg `-0.0065` n `6`; index avg `0.011` n `27`; metal avg `-0.0769` n `21`; unknown avg `1.5693` n `1263`
- 1h: commodity avg `-0.036` n `13`; crypto_alt avg `0.2358` n `240`; crypto_major avg `0.1018` n `8`; equity avg `0.355` n `168`; fx avg `-0.0304` n `6`; index avg `0.0495` n `27`; metal avg `0.0926` n `21`; unknown avg `0.5357` n `1253`
- 4h: commodity avg `-0.1342` n `13`; crypto_alt avg `0.9572` n `240`; crypto_major avg `0.5038` n `8`; equity avg `1.5831` n `168`; fx avg `-0.1468` n `6`; index avg `0.2243` n `27`; metal avg `0.3185` n `21`; unknown avg `377.785` n `1233`
- 24h: commodity avg `-0.0721` n `13`; crypto_alt avg `0.2854` n `240`; crypto_major avg `-1.1379` n `8`; equity avg `2.3717` n `168`; fx avg `-0.2008` n `6`; index avg `0.1812` n `27`; metal avg `1.3379` n `21`; unknown avg `231.8781` n `982`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
