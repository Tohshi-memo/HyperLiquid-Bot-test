# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T18:22:33.659785+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0567` n `13`; crypto_alt avg `-0.0364` n `240`; crypto_major avg `0.1241` n `8`; equity avg `0.2227` n `169`; fx avg `0.0096` n `6`; index avg `0.0186` n `27`; metal avg `0.011` n `21`; unknown avg `0.1962` n `1279`
- 1h: commodity avg `0.0154` n `13`; crypto_alt avg `-0.1758` n `240`; crypto_major avg `-0.2583` n `8`; equity avg `0.1132` n `169`; fx avg `-0.0089` n `6`; index avg `0.0247` n `27`; metal avg `0.0374` n `21`; unknown avg `-0.1971` n `1263`
- 4h: commodity avg `0.0475` n `13`; crypto_alt avg `-1.1279` n `240`; crypto_major avg `-0.9049` n `8`; equity avg `-0.5181` n `169`; fx avg `-0.095` n `6`; index avg `-0.0795` n `27`; metal avg `-0.4367` n `21`; unknown avg `-0.0592` n `1253`
- 24h: commodity avg `0.0117` n `13`; crypto_alt avg `-1.5138` n `240`; crypto_major avg `-1.7196` n `8`; equity avg `-1.5221` n `169`; fx avg `-0.1276` n `6`; index avg `-0.1264` n `27`; metal avg `-0.8623` n `21`; unknown avg `1.7298` n `1021`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.174`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
