# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T14:37:29.627410+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0116` n `13`; crypto_alt avg `0.4577` n `239`; crypto_major avg `0.3847` n `8`; equity avg `1.449` n `168`; fx avg `0.0109` n `6`; index avg `0.0644` n `27`; metal avg `0.0218` n `21`; unknown avg `0.936` n `1265`
- 1h: commodity avg `-0.0592` n `13`; crypto_alt avg `-0.0923` n `239`; crypto_major avg `-0.111` n `8`; equity avg `1.2991` n `168`; fx avg `-0.0241` n `6`; index avg `0.0763` n `27`; metal avg `-0.0536` n `21`; unknown avg `41.6426` n `1263`
- 4h: commodity avg `-0.1009` n `13`; crypto_alt avg `-0.5949` n `239`; crypto_major avg `-0.7109` n `8`; equity avg `0.538` n `168`; fx avg `-0.0796` n `6`; index avg `0.0069` n `27`; metal avg `-0.3658` n `21`; unknown avg `241.7833` n `1205`
- 24h: commodity avg `0.1111` n `13`; crypto_alt avg `-0.0524` n `239`; crypto_major avg `-0.3262` n `8`; equity avg `1.8649` n `168`; fx avg `-0.2249` n `6`; index avg `0.2299` n `27`; metal avg `-0.4244` n `20`; unknown avg `11.6121` n `1023`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
