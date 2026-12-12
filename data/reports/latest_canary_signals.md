# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T06:37:29.622627+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0188` n `13`; crypto_alt avg `-0.1368` n `240`; crypto_major avg `-0.0878` n `8`; equity avg `0.043` n `169`; fx avg `0.0032` n `6`; index avg `0.0032` n `27`; metal avg `-0.0046` n `21`; unknown avg `-0.0583` n `1273`
- 1h: commodity avg `-0.0656` n `13`; crypto_alt avg `-0.2109` n `240`; crypto_major avg `-0.0712` n `8`; equity avg `0.0968` n `169`; fx avg `0.0` n `6`; index avg `0.0013` n `27`; metal avg `0.0105` n `21`; unknown avg `-0.0747` n `1239`
- 4h: commodity avg `-0.1341` n `13`; crypto_alt avg `-0.0825` n `240`; crypto_major avg `0.4713` n `8`; equity avg `0.0132` n `169`; fx avg `0.0172` n `6`; index avg `-0.0144` n `27`; metal avg `0.0181` n `21`; unknown avg `-0.1701` n `1221`
- 24h: commodity avg `-1.0` n `13`; crypto_alt avg `0.8207` n `240`; crypto_major avg `0.8968` n `8`; equity avg `2.0625` n `169`; fx avg `-0.0516` n `6`; index avg `0.2857` n `27`; metal avg `0.5799` n `21`; unknown avg `7.0422` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
