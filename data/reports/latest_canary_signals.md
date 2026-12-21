# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T19:37:39.702764+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0271` n `13`; crypto_alt avg `-0.113` n `240`; crypto_major avg `-0.0865` n `8`; equity avg `-0.0248` n `188`; fx avg `0.0016` n `6`; index avg `-0.0002` n `27`; metal avg `-0.003` n `21`; unknown avg `0.0224` n `1294`
- 1h: commodity avg `-0.0205` n `13`; crypto_alt avg `-0.2481` n `240`; crypto_major avg `-0.3103` n `8`; equity avg `-0.1739` n `188`; fx avg `0.0036` n `6`; index avg `0.0124` n `27`; metal avg `0.0147` n `21`; unknown avg `0.6844` n `1268`
- 4h: commodity avg `-0.0155` n `13`; crypto_alt avg `-0.3247` n `240`; crypto_major avg `-0.4995` n `8`; equity avg `0.2101` n `188`; fx avg `-0.0264` n `6`; index avg `0.0143` n `27`; metal avg `0.0543` n `21`; unknown avg `0.5721` n `1256`
- 24h: commodity avg `0.1548` n `13`; crypto_alt avg `-4.0077` n `240`; crypto_major avg `-3.828` n `8`; equity avg `-0.1886` n `187`; fx avg `-0.13` n `6`; index avg `-0.0042` n `27`; metal avg `-0.2186` n `21`; unknown avg `-1.6119` n `860`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
