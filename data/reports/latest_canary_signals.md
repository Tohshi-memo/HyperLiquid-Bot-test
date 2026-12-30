# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T14:07:28.516901+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0873` n `13`; crypto_alt avg `0.1254` n `240`; crypto_major avg `0.0749` n `8`; equity avg `0.0429` n `206`; fx avg `0.0047` n `6`; index avg `0.0052` n `27`; metal avg `0.1065` n `21`; unknown avg `1.4692` n `1482`
- 1h: commodity avg `-0.0393` n `13`; crypto_alt avg `0.1336` n `240`; crypto_major avg `0.1889` n `8`; equity avg `0.0236` n `206`; fx avg `0.0431` n `6`; index avg `-0.0105` n `27`; metal avg `0.2562` n `21`; unknown avg `2.1758` n `1484`
- 4h: commodity avg `0.1294` n `13`; crypto_alt avg `0.4062` n `240`; crypto_major avg `0.3279` n `8`; equity avg `0.3342` n `206`; fx avg `0.0259` n `6`; index avg `0.0372` n `27`; metal avg `0.074` n `21`; unknown avg `0.5693` n `1464`
- 24h: commodity avg `-0.7799` n `13`; crypto_alt avg `2.2901` n `240`; crypto_major avg `0.5759` n `8`; equity avg `-0.5749` n `206`; fx avg `-0.1958` n `6`; index avg `-0.0129` n `27`; metal avg `-0.4093` n `21`; unknown avg `1.0288` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.169`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
