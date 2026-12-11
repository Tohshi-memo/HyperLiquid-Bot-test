# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T02:37:32.495507+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0436` n `13`; crypto_alt avg `-0.1336` n `240`; crypto_major avg `-0.2266` n `8`; equity avg `-0.0765` n `169`; fx avg `0.0104` n `6`; index avg `-0.0239` n `27`; metal avg `-0.0974` n `21`; unknown avg `-0.2617` n `1272`
- 1h: commodity avg `-0.1985` n `13`; crypto_alt avg `-0.5347` n `240`; crypto_major avg `-0.4816` n `8`; equity avg `-0.3474` n `169`; fx avg `0.0136` n `6`; index avg `-0.053` n `27`; metal avg `-0.2289` n `21`; unknown avg `-0.2394` n `1258`
- 4h: commodity avg `-0.2809` n `13`; crypto_alt avg `-0.5467` n `240`; crypto_major avg `-0.6798` n `8`; equity avg `-1.1122` n `169`; fx avg `0.061` n `6`; index avg `-0.1585` n `27`; metal avg `-0.4077` n `21`; unknown avg `188.1545` n `1208`
- 24h: commodity avg `-0.0838` n `13`; crypto_alt avg `-1.8392` n `240`; crypto_major avg `-3.0468` n `8`; equity avg `-4.2955` n `169`; fx avg `-0.074` n `6`; index avg `-0.537` n `27`; metal avg `-1.1907` n `21`; unknown avg `575.1078` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
