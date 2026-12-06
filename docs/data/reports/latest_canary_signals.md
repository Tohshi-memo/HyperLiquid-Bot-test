# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T00:22:23.358373+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `0.0121` n `240`; crypto_major avg `0.1404` n `8`; equity avg `-0.0035` n `169`; fx avg `0.0023` n `6`; index avg `0.0075` n `27`; metal avg `0.003` n `21`; unknown avg `0.0273` n `1259`
- 1h: commodity avg `0.0055` n `13`; crypto_alt avg `1.0181` n `240`; crypto_major avg `1.0321` n `8`; equity avg `0.1761` n `169`; fx avg `-0.0215` n `6`; index avg `-0.0546` n `27`; metal avg `0.0354` n `21`; unknown avg `3.5571` n `1243`
- 4h: commodity avg `0.0357` n `13`; crypto_alt avg `1.213` n `240`; crypto_major avg `0.4641` n `8`; equity avg `-0.1216` n `169`; fx avg `0.0304` n `6`; index avg `-0.1451` n `27`; metal avg `0.0156` n `21`; unknown avg `3.0317` n `1193`
- 24h: commodity avg `-0.037` n `13`; crypto_alt avg `0.8386` n `240`; crypto_major avg `-2.4246` n `8`; equity avg `0.4316` n `169`; fx avg `0.0386` n `6`; index avg `-0.065` n `27`; metal avg `0.0577` n `21`; unknown avg `252.7977` n `1052`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
