# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T13:52:26.460296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0157` n `13`; crypto_alt avg `-0.1781` n `240`; crypto_major avg `-0.2261` n `8`; equity avg `-0.1425` n `169`; fx avg `-0.0002` n `6`; index avg `-0.0151` n `27`; metal avg `-0.0946` n `21`; unknown avg `-0.0398` n `1273`
- 1h: commodity avg `0.0418` n `13`; crypto_alt avg `-0.078` n `240`; crypto_major avg `-0.2845` n `8`; equity avg `-0.0712` n `169`; fx avg `-0.0337` n `6`; index avg `-0.0222` n `27`; metal avg `-0.0504` n `21`; unknown avg `4.124` n `1259`
- 4h: commodity avg `-0.1752` n `13`; crypto_alt avg `0.4246` n `240`; crypto_major avg `-0.5831` n `8`; equity avg `0.862` n `169`; fx avg `-0.0344` n `6`; index avg `0.0946` n `27`; metal avg `-0.0125` n `21`; unknown avg `0.8272` n `1245`
- 24h: commodity avg `-0.8876` n `13`; crypto_alt avg `-1.7901` n `240`; crypto_major avg `-3.2486` n `8`; equity avg `-2.339` n `169`; fx avg `-0.0984` n `6`; index avg `-0.3903` n `27`; metal avg `-0.6761` n `21`; unknown avg `314.429` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1409`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
