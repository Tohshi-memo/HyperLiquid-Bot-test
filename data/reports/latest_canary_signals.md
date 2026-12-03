# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T03:37:33.349624+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0272` n `13`; crypto_alt avg `-0.1627` n `240`; crypto_major avg `-0.0991` n `8`; equity avg `0.0909` n `168`; fx avg `-0.0113` n `6`; index avg `0.0096` n `27`; metal avg `0.0886` n `21`; unknown avg `-0.2097` n `1265`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `-0.0029` n `240`; crypto_major avg `0.0999` n `8`; equity avg `0.4282` n `168`; fx avg `-0.0306` n `6`; index avg `0.0481` n `27`; metal avg `0.1521` n `21`; unknown avg `-0.2023` n `1255`
- 4h: commodity avg `-0.1042` n `13`; crypto_alt avg `0.5948` n `240`; crypto_major avg `0.3825` n `8`; equity avg `1.7596` n `168`; fx avg `-0.1491` n `6`; index avg `0.235` n `27`; metal avg `0.4606` n `21`; unknown avg `336.8773` n `1235`
- 24h: commodity avg `-0.0369` n `13`; crypto_alt avg `0.3295` n `240`; crypto_major avg `-0.9828` n `8`; equity avg `2.573` n `168`; fx avg `-0.1986` n `6`; index avg `0.2222` n `27`; metal avg `1.4106` n `21`; unknown avg `231.6022` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.054`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0467`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
