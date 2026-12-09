# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T21:58:51.353035+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0798` n `13`; crypto_alt avg `0.1391` n `240`; crypto_major avg `-0.1919` n `8`; equity avg `0.1139` n `169`; fx avg `-0.0007` n `6`; index avg `0.0032` n `27`; metal avg `-0.0139` n `21`; unknown avg `16.9495` n `1272`
- 1h: commodity avg `-0.0257` n `13`; crypto_alt avg `0.5392` n `240`; crypto_major avg `0.2401` n `8`; equity avg `0.9669` n `169`; fx avg `-0.0029` n `6`; index avg `0.063` n `27`; metal avg `-0.0146` n `21`; unknown avg `34.1018` n `1214`
- 4h: commodity avg `0.0026` n `13`; crypto_alt avg `0.3496` n `240`; crypto_major avg `-0.2635` n `8`; equity avg `1.1806` n `169`; fx avg `0.0102` n `6`; index avg `0.0887` n `27`; metal avg `0.3728` n `21`; unknown avg `0.9356` n `1190`
- 24h: commodity avg `-0.2317` n `13`; crypto_alt avg `0.292` n `240`; crypto_major avg `3.0561` n `8`; equity avg `2.5962` n `169`; fx avg `0.1249` n `6`; index avg `0.1787` n `27`; metal avg `0.666` n `21`; unknown avg `2.686` n `1050`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
