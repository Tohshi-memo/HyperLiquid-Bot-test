# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T05:07:29.013396+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `0.1557` n `240`; crypto_major avg `-0.0262` n `8`; equity avg `-0.0662` n `170`; fx avg `0.0068` n `6`; index avg `-0.0131` n `27`; metal avg `-0.0278` n `21`; unknown avg `-0.042` n `1258`
- 1h: commodity avg `-0.0213` n `13`; crypto_alt avg `0.3474` n `240`; crypto_major avg `-0.0823` n `8`; equity avg `0.0796` n `170`; fx avg `-0.005` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0383` n `21`; unknown avg `-0.2557` n `1252`
- 4h: commodity avg `0.2434` n `13`; crypto_alt avg `1.8563` n `240`; crypto_major avg `0.872` n `8`; equity avg `0.7038` n `170`; fx avg `-0.0272` n `6`; index avg `0.0285` n `27`; metal avg `0.1574` n `21`; unknown avg `0.1485` n `1228`
- 24h: commodity avg `1.0903` n `13`; crypto_alt avg `1.2944` n `240`; crypto_major avg `0.1499` n `8`; equity avg `2.8629` n `170`; fx avg `-0.1379` n `6`; index avg `0.2113` n `27`; metal avg `0.1025` n `21`; unknown avg `1.5639` n `1079`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.045`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0417`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.032`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0308`, n `668`, weak_sample_signal
