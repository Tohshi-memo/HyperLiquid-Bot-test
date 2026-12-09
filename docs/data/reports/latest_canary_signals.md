# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T04:22:25.872186+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.07` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `0.0538` n `240`; crypto_major avg `-0.0744` n `8`; equity avg `-0.1629` n `169`; fx avg `0.0173` n `6`; index avg `-0.0249` n `27`; metal avg `0.0075` n `21`; unknown avg `1.4085` n `1262`
- 1h: commodity avg `-0.0245` n `13`; crypto_alt avg `0.1703` n `240`; crypto_major avg `0.4336` n `8`; equity avg `-0.2417` n `169`; fx avg `0.0281` n `6`; index avg `-0.0345` n `27`; metal avg `0.1048` n `21`; unknown avg `41.0378` n `1248`
- 4h: commodity avg `-0.0957` n `13`; crypto_alt avg `-0.9544` n `240`; crypto_major avg `-0.5946` n `8`; equity avg `-0.9349` n `169`; fx avg `-0.0252` n `6`; index avg `-0.071` n `27`; metal avg `0.1649` n `21`; unknown avg `4.2414` n `1248`
- 24h: commodity avg `0.1691` n `13`; crypto_alt avg `-0.6429` n `240`; crypto_major avg `-0.1606` n `8`; equity avg `-1.7934` n `169`; fx avg `0.1113` n `6`; index avg `-0.0588` n `27`; metal avg `-0.1307` n `21`; unknown avg `1.8096` n `1076`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
