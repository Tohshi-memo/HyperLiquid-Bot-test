# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T08:37:39.352192+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0571` n `13`; crypto_alt avg `0.6153` n `240`; crypto_major avg `0.8335` n `8`; equity avg `0.4585` n `169`; fx avg `0.0159` n `6`; index avg `0.0728` n `27`; metal avg `0.067` n `21`; unknown avg `0.6253` n `1224`
- 1h: commodity avg `-0.0957` n `13`; crypto_alt avg `0.1946` n `240`; crypto_major avg `0.3771` n `8`; equity avg `-0.0244` n `169`; fx avg `0.0381` n `6`; index avg `0.0259` n `27`; metal avg `0.1742` n `21`; unknown avg `525.8752` n `1150`
- 4h: commodity avg `-0.3887` n `13`; crypto_alt avg `-0.6733` n `240`; crypto_major avg `-0.6115` n `8`; equity avg `-0.2675` n `169`; fx avg `0.0293` n `6`; index avg `-0.0514` n `27`; metal avg `0.4383` n `21`; unknown avg `583.2813` n `1052`
- 24h: commodity avg `-0.3645` n `13`; crypto_alt avg `-2.8853` n `240`; crypto_major avg `-2.5512` n `8`; equity avg `-3.6867` n `169`; fx avg `-0.0633` n `6`; index avg `-0.5131` n `27`; metal avg `-0.6673` n `21`; unknown avg `272.9097` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
