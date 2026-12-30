# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T13:52:38.175105+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1294` n `13`; crypto_alt avg `0.006` n `240`; crypto_major avg `0.1395` n `8`; equity avg `0.0336` n `206`; fx avg `0.0052` n `6`; index avg `-0.0047` n `27`; metal avg `0.0516` n `21`; unknown avg `1.6589` n `1502`
- 1h: commodity avg `-0.0881` n `13`; crypto_alt avg `0.0292` n `240`; crypto_major avg `0.0638` n `8`; equity avg `-0.0509` n `206`; fx avg `0.0101` n `6`; index avg `-0.024` n `27`; metal avg `0.2289` n `21`; unknown avg `1.9521` n `1482`
- 4h: commodity avg `-0.0058` n `13`; crypto_alt avg `0.352` n `240`; crypto_major avg `0.3524` n `8`; equity avg `0.2481` n `206`; fx avg `0.019` n `6`; index avg `0.0229` n `27`; metal avg `-0.0274` n `21`; unknown avg `0.209` n `1462`
- 24h: commodity avg `-0.845` n `13`; crypto_alt avg `1.936` n `240`; crypto_major avg `0.4821` n `8`; equity avg `-0.4947` n `206`; fx avg `-0.1971` n `6`; index avg `-0.0089` n `27`; metal avg `-0.5523` n `21`; unknown avg `0.878` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1687`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1585`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
