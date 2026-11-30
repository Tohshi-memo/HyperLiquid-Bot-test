# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T00:07:34.187214+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.7316` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0329` n `13`; crypto_alt avg `0.0662` n `239`; crypto_major avg `0.1578` n `8`; equity avg `0.1213` n `168`; fx avg `0.0026` n `6`; index avg `0.0206` n `27`; metal avg `0.0592` n `21`; unknown avg `0.3118` n `1247`
- 1h: commodity avg `0.0061` n `13`; crypto_alt avg `1.5652` n `239`; crypto_major avg `1.921` n `8`; equity avg `0.7627` n `168`; fx avg `0.0095` n `6`; index avg `0.0883` n `27`; metal avg `0.1894` n `21`; unknown avg `83.9031` n `1209`
- 4h: commodity avg `-0.133` n `13`; crypto_alt avg `-0.7566` n `239`; crypto_major avg `-0.5242` n `8`; equity avg `-0.3773` n `168`; fx avg `0.0201` n `6`; index avg `-0.0204` n `27`; metal avg `0.1` n `21`; unknown avg `246.46` n `1141`
- 24h: commodity avg `-0.2859` n `13`; crypto_alt avg `0.1706` n `239`; crypto_major avg `1.2944` n `8`; equity avg `1.5659` n `168`; fx avg `0.0154` n `6`; index avg `0.1846` n `27`; metal avg `0.1939` n `20`; unknown avg `252.9093` n `994`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
