# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T01:22:58.135690+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `0.3461` n `240`; crypto_major avg `0.1749` n `8`; equity avg `-0.033` n `206`; fx avg `0.009` n `6`; index avg `-0.0146` n `27`; metal avg `0.0004` n `21`; unknown avg `0.5944` n `1510`
- 1h: commodity avg `-0.0894` n `13`; crypto_alt avg `0.147` n `240`; crypto_major avg `0.0404` n `8`; equity avg `0.1899` n `206`; fx avg `-0.0052` n `6`; index avg `0.0464` n `27`; metal avg `-0.0877` n `21`; unknown avg `0.9771` n `1484`
- 4h: commodity avg `-0.0931` n `13`; crypto_alt avg `0.4313` n `240`; crypto_major avg `0.2545` n `8`; equity avg `-0.0239` n `206`; fx avg `0.0277` n `6`; index avg `0.0294` n `27`; metal avg `-0.0819` n `21`; unknown avg `2.3134` n `1402`
- 24h: commodity avg `-0.4659` n `13`; crypto_alt avg `-0.2951` n `240`; crypto_major avg `-2.2518` n `8`; equity avg `-1.2926` n `206`; fx avg `-0.1331` n `6`; index avg `-0.0684` n `27`; metal avg `-0.5507` n `21`; unknown avg `1.2705` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
