# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T06:07:31.561231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1183` n `13`; crypto_alt avg `0.2294` n `240`; crypto_major avg `0.1327` n `8`; equity avg `0.0697` n `206`; fx avg `0.0022` n `6`; index avg `0.0084` n `27`; metal avg `0.0248` n `21`; unknown avg `0.7993` n `1462`
- 1h: commodity avg `-0.1618` n `13`; crypto_alt avg `0.7307` n `240`; crypto_major avg `0.7263` n `8`; equity avg `0.2223` n `206`; fx avg `0.0043` n `6`; index avg `0.0096` n `27`; metal avg `0.1057` n `21`; unknown avg `2.6326` n `1460`
- 4h: commodity avg `-0.1666` n `13`; crypto_alt avg `1.7156` n `240`; crypto_major avg `1.2092` n `8`; equity avg `0.3998` n `206`; fx avg `-0.0642` n `6`; index avg `0.0388` n `27`; metal avg `0.2449` n `21`; unknown avg `1.9154` n `1432`
- 24h: commodity avg `-0.8005` n `13`; crypto_alt avg `0.9021` n `240`; crypto_major avg `-1.0806` n `8`; equity avg `-1.1135` n `206`; fx avg `-0.0993` n `6`; index avg `-0.0568` n `27`; metal avg `-0.4213` n `21`; unknown avg `3.8791` n `1082`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1656`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1542`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1397`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
