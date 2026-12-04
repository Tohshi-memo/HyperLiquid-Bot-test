# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T10:52:26.994041+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0233` n `13`; crypto_alt avg `-0.2015` n `240`; crypto_major avg `-0.3595` n `8`; equity avg `-0.1392` n `169`; fx avg `0.0026` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0141` n `21`; unknown avg `0.4412` n `1263`
- 1h: commodity avg `-0.0482` n `13`; crypto_alt avg `0.4855` n `240`; crypto_major avg `0.7022` n `8`; equity avg `0.542` n `169`; fx avg `-0.0113` n `6`; index avg `0.0553` n `27`; metal avg `0.0138` n `21`; unknown avg `0.3798` n `1249`
- 4h: commodity avg `-0.3799` n `13`; crypto_alt avg `-0.6359` n `240`; crypto_major avg `-0.8983` n `8`; equity avg `0.3679` n `169`; fx avg `-0.0147` n `6`; index avg `0.0349` n `27`; metal avg `0.0857` n `21`; unknown avg `-0.3753` n `1165`
- 24h: commodity avg `-0.6432` n `13`; crypto_alt avg `0.3595` n `240`; crypto_major avg `-0.2549` n `8`; equity avg `-0.9645` n `169`; fx avg `-0.0389` n `6`; index avg `-0.1708` n `27`; metal avg `-0.9542` n `21`; unknown avg `159.4105` n `1096`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
