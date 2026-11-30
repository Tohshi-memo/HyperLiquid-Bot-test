# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T19:22:24.828014+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1117` n `13`; crypto_alt avg `-0.114` n `239`; crypto_major avg `-0.0502` n `8`; equity avg `-0.0908` n `168`; fx avg `-0.0021` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0236` n `21`; unknown avg `-0.3017` n `1265`
- 1h: commodity avg `-0.2279` n `13`; crypto_alt avg `-0.1442` n `239`; crypto_major avg `-0.3583` n `8`; equity avg `-0.2257` n `168`; fx avg `0.0097` n `6`; index avg `-0.0317` n `27`; metal avg `-0.0618` n `21`; unknown avg `0.1999` n `1259`
- 4h: commodity avg `-0.5303` n `13`; crypto_alt avg `0.167` n `239`; crypto_major avg `-0.5033` n `8`; equity avg `0.5125` n `168`; fx avg `-0.0239` n `6`; index avg `0.043` n `27`; metal avg `-0.0772` n `21`; unknown avg `1.4687` n `1249`
- 24h: commodity avg `-0.5146` n `13`; crypto_alt avg `-1.2383` n `239`; crypto_major avg `-1.9944` n `8`; equity avg `1.7734` n `168`; fx avg `-0.2438` n `6`; index avg `0.2474` n `27`; metal avg `-0.4594` n `21`; unknown avg `145.8986` n `1027`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0473`, n `668`, weak_sample_signal
