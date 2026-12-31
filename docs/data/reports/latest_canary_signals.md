# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T07:52:29.326750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0104` n `13`; crypto_alt avg `0.1632` n `240`; crypto_major avg `0.0574` n `8`; equity avg `-0.0258` n `209`; fx avg `-0.0222` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0456` n `21`; unknown avg `-0.1649` n `1505`
- 1h: commodity avg `0.0058` n `13`; crypto_alt avg `0.2293` n `240`; crypto_major avg `0.2057` n `8`; equity avg `-0.1292` n `209`; fx avg `-0.0038` n `6`; index avg `-0.0141` n `27`; metal avg `-0.1342` n `21`; unknown avg `2.2174` n `1474`
- 4h: commodity avg `-0.0144` n `13`; crypto_alt avg `0.0605` n `240`; crypto_major avg `0.1302` n `8`; equity avg `-0.529` n `209`; fx avg `-0.0336` n `6`; index avg `-0.05` n `27`; metal avg `-0.0613` n `21`; unknown avg `4.267` n `1430`
- 24h: commodity avg `0.3185` n `13`; crypto_alt avg `2.6797` n `240`; crypto_major avg `3.6198` n `8`; equity avg `-0.71` n `209`; fx avg `-0.1596` n `6`; index avg `-0.177` n `27`; metal avg `0.8241` n `21`; unknown avg `16.1827` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.163`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
