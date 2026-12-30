# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T22:07:34.850414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0033` n `13`; crypto_alt avg `0.3342` n `240`; crypto_major avg `0.1683` n `8`; equity avg `0.1029` n `206`; fx avg `0.0106` n `6`; index avg `0.0035` n `27`; metal avg `0.0038` n `21`; unknown avg `3.1384` n `1463`
- 1h: commodity avg `0.0928` n `13`; crypto_alt avg `0.9781` n `240`; crypto_major avg `1.1903` n `8`; equity avg `0.1043` n `206`; fx avg `0.0173` n `6`; index avg `-0.0094` n `27`; metal avg `0.0461` n `21`; unknown avg `115.2201` n `1453`
- 4h: commodity avg `0.146` n `13`; crypto_alt avg `0.2442` n `240`; crypto_major avg `0.7947` n `8`; equity avg `0.1106` n `206`; fx avg `-0.0066` n `6`; index avg `-0.0137` n `27`; metal avg `0.1023` n `21`; unknown avg `1.008` n `1207`
- 24h: commodity avg `-0.4798` n `13`; crypto_alt avg `1.6335` n `240`; crypto_major avg `0.7441` n `8`; equity avg `-0.6412` n `206`; fx avg `-0.0727` n `6`; index avg `-0.1082` n `27`; metal avg `-0.2202` n `21`; unknown avg `2.3972` n `1154`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1896`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1766`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1337`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
