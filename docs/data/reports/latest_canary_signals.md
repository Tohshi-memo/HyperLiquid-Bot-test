# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T09:22:30.775326+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `-0.0065` n `240`; crypto_major avg `-0.0046` n `8`; equity avg `-0.0276` n `212`; fx avg `0.0` n `6`; index avg `0.0022` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.2993` n `1501`
- 1h: commodity avg `0.0037` n `13`; crypto_alt avg `-0.1239` n `240`; crypto_major avg `0.0734` n `8`; equity avg `-0.0344` n `212`; fx avg `0.0009` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0024` n `21`; unknown avg `24.9172` n `1467`
- 4h: commodity avg `0.0202` n `13`; crypto_alt avg `0.3891` n `240`; crypto_major avg `0.4611` n `8`; equity avg `-0.039` n `212`; fx avg `-0.0053` n `6`; index avg `0.0013` n `27`; metal avg `-0.0049` n `21`; unknown avg `-0.2641` n `1393`
- 24h: commodity avg `0.0746` n `13`; crypto_alt avg `-1.5192` n `240`; crypto_major avg `-1.3287` n `8`; equity avg `-0.49` n `212`; fx avg `-0.0671` n `6`; index avg `-0.058` n `27`; metal avg `0.0258` n `21`; unknown avg `0.0388` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1308`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
