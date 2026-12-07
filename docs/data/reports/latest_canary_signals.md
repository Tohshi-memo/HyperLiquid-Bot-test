# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T16:52:34.869609+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3413` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `-0.3133` n `240`; crypto_major avg `-0.1848` n `8`; equity avg `0.123` n `169`; fx avg `0.0048` n `6`; index avg `0.0248` n `27`; metal avg `-0.0151` n `21`; unknown avg `0.0655` n `1272`
- 1h: commodity avg `-0.2243` n `13`; crypto_alt avg `-1.07` n `240`; crypto_major avg `-1.3482` n `8`; equity avg `-0.1817` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0363` n `21`; unknown avg `1.5621` n `1242`
- 4h: commodity avg `-0.2653` n `13`; crypto_alt avg `-0.1553` n `240`; crypto_major avg `-0.7186` n `8`; equity avg `-0.8783` n `169`; fx avg `0.0225` n `6`; index avg `-0.0641` n `27`; metal avg `-0.0801` n `21`; unknown avg `1.2797` n `1244`
- 24h: commodity avg `-0.5544` n `13`; crypto_alt avg `-0.6062` n `240`; crypto_major avg `-1.3091` n `8`; equity avg `-3.646` n `169`; fx avg `-0.0578` n `6`; index avg `-0.3033` n `27`; metal avg `-0.4864` n `21`; unknown avg `96.1983` n `1033`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
