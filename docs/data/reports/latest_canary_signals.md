# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T11:37:28.748377+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `0.0267` n `240`; crypto_major avg `-0.0877` n `8`; equity avg `-0.0015` n `212`; fx avg `-0.0054` n `6`; index avg `0.0012` n `27`; metal avg `-0.003` n `21`; unknown avg `0.62` n `1503`
- 1h: commodity avg `0.0031` n `13`; crypto_alt avg `0.2773` n `240`; crypto_major avg `0.0597` n `8`; equity avg `-0.0193` n `212`; fx avg `-0.0129` n `6`; index avg `-0.0013` n `27`; metal avg `0.0072` n `21`; unknown avg `0.5952` n `1479`
- 4h: commodity avg `-0.0498` n `13`; crypto_alt avg `0.612` n `240`; crypto_major avg `0.7586` n `8`; equity avg `-0.0779` n `212`; fx avg `-0.0081` n `6`; index avg `-0.0077` n `27`; metal avg `0.0193` n `21`; unknown avg `2.5137` n `1415`
- 24h: commodity avg `-0.0713` n `13`; crypto_alt avg `-0.8087` n `240`; crypto_major avg `-1.5921` n `8`; equity avg `-0.6431` n `212`; fx avg `-0.0765` n `6`; index avg `-0.0676` n `27`; metal avg `0.0819` n `21`; unknown avg `-0.0997` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
