# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T09:52:30.813315+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `0.1136` n `240`; crypto_major avg `0.1545` n `8`; equity avg `-0.0344` n `170`; fx avg `-0.0037` n `6`; index avg `0.0006` n `27`; metal avg `-0.0598` n `21`; unknown avg `0.251` n `1278`
- 1h: commodity avg `0.0043` n `13`; crypto_alt avg `0.2031` n `240`; crypto_major avg `0.0303` n `8`; equity avg `0.6585` n `170`; fx avg `0.0028` n `6`; index avg `0.0626` n `27`; metal avg `-0.0072` n `21`; unknown avg `-0.0519` n `1260`
- 4h: commodity avg `-0.0736` n `13`; crypto_alt avg `0.4307` n `240`; crypto_major avg `0.5092` n `8`; equity avg `1.1506` n `170`; fx avg `0.0177` n `6`; index avg `0.1399` n `27`; metal avg `0.0792` n `21`; unknown avg `0.0571` n `1152`
- 24h: commodity avg `0.976` n `13`; crypto_alt avg `2.9814` n `240`; crypto_major avg `2.377` n `8`; equity avg `4.3488` n `170`; fx avg `-0.1595` n `6`; index avg `0.3913` n `27`; metal avg `0.5821` n `21`; unknown avg `2.3747` n `1099`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0497`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0444`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0442`, n `668`, weak_sample_signal
