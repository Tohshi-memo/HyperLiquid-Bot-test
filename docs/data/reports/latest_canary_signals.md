# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T15:37:27.340796+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0352` n `13`; crypto_alt avg `-0.0368` n `240`; crypto_major avg `-0.2223` n `8`; equity avg `-0.6354` n `169`; fx avg `-0.0102` n `6`; index avg `-0.075` n `27`; metal avg `-0.1176` n `21`; unknown avg `-0.2296` n `1272`
- 1h: commodity avg `-0.1439` n `13`; crypto_alt avg `-0.5857` n `240`; crypto_major avg `-1.0518` n `8`; equity avg `-1.8481` n `169`; fx avg `-0.0124` n `6`; index avg `-0.2634` n `27`; metal avg `-0.3364` n `21`; unknown avg `0.6445` n `1256`
- 4h: commodity avg `0.4516` n `13`; crypto_alt avg `-0.3821` n `240`; crypto_major avg `-0.7883` n `8`; equity avg `-1.3207` n `169`; fx avg `-0.099` n `6`; index avg `-0.1739` n `27`; metal avg `-0.4647` n `21`; unknown avg `-0.4414` n `1244`
- 24h: commodity avg `0.1573` n `13`; crypto_alt avg `-1.5056` n `240`; crypto_major avg `-4.0786` n `8`; equity avg `-1.8561` n `169`; fx avg `-0.1303` n `6`; index avg `-0.234` n `27`; metal avg `-0.6118` n `21`; unknown avg `76.2452` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
