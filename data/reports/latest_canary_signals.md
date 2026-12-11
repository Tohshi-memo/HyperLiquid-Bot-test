# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T00:52:23.940879+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0155` n `13`; crypto_alt avg `0.4376` n `240`; crypto_major avg `0.5991` n `8`; equity avg `0.4327` n `169`; fx avg `-0.0183` n `6`; index avg `0.0679` n `27`; metal avg `0.1712` n `21`; unknown avg `1.15` n `1272`
- 1h: commodity avg `-0.1128` n `13`; crypto_alt avg `0.307` n `240`; crypto_major avg `0.5615` n `8`; equity avg `0.109` n `169`; fx avg `0.0306` n `6`; index avg `0.0267` n `27`; metal avg `0.0565` n `21`; unknown avg `40.7971` n `1242`
- 4h: commodity avg `-0.2838` n `13`; crypto_alt avg `-0.4215` n `240`; crypto_major avg `-0.333` n `8`; equity avg `-1.2027` n `169`; fx avg `0.0333` n `6`; index avg `-0.0731` n `27`; metal avg `-0.2028` n `21`; unknown avg `246.3291` n `1166`
- 24h: commodity avg `-0.0995` n `13`; crypto_alt avg `-1.6318` n `240`; crypto_major avg `-3.1283` n `8`; equity avg `-5.0746` n `169`; fx avg `-0.1056` n `6`; index avg `-0.5088` n `27`; metal avg `-1.3116` n `21`; unknown avg `576.6616` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1573`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
