# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T00:37:33.118856+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `0.0998` n `240`; crypto_major avg `0.0884` n `8`; equity avg `0.114` n `206`; fx avg `0.0021` n `6`; index avg `0.0438` n `27`; metal avg `0.0096` n `21`; unknown avg `-0.0732` n `1508`
- 1h: commodity avg `0.0355` n `13`; crypto_alt avg `0.1431` n `240`; crypto_major avg `0.1043` n `8`; equity avg `0.0132` n `206`; fx avg `0.045` n `6`; index avg `0.0236` n `27`; metal avg `0.0186` n `21`; unknown avg `1.1505` n `1458`
- 4h: commodity avg `0.0228` n `13`; crypto_alt avg `0.6323` n `240`; crypto_major avg `0.4545` n `8`; equity avg `-0.2274` n `206`; fx avg `0.0267` n `6`; index avg `0.0133` n `27`; metal avg `0.0031` n `21`; unknown avg `0.5512` n `1234`
- 24h: commodity avg `-0.2567` n `13`; crypto_alt avg `-0.0774` n `240`; crypto_major avg `-2.1113` n `8`; equity avg `-1.4305` n `206`; fx avg `-0.1453` n `6`; index avg `-0.0893` n `27`; metal avg `-0.3518` n `21`; unknown avg `1.3209` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1625`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
