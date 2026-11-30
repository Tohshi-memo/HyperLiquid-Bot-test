# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T07:22:26.619963+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.084` n `13`; crypto_alt avg `-0.0936` n `239`; crypto_major avg `-0.0905` n `8`; equity avg `-0.0384` n `168`; fx avg `-0.0026` n `6`; index avg `0.0063` n `27`; metal avg `0.0162` n `21`; unknown avg `0.1716` n `1257`
- 1h: commodity avg `-0.0366` n `13`; crypto_alt avg `0.2461` n `239`; crypto_major avg `0.2082` n `8`; equity avg `0.2088` n `168`; fx avg `0.0558` n `6`; index avg `0.0386` n `27`; metal avg `-0.0287` n `21`; unknown avg `39.7699` n `1255`
- 4h: commodity avg `0.0578` n `13`; crypto_alt avg `-0.2467` n `239`; crypto_major avg `-0.3495` n `8`; equity avg `0.6928` n `168`; fx avg `-0.0171` n `6`; index avg `0.1168` n `27`; metal avg `-0.0372` n `21`; unknown avg `26.4807` n `1233`
- 24h: commodity avg `0.1315` n `13`; crypto_alt avg `1.3259` n `239`; crypto_major avg `1.8108` n `8`; equity avg `2.2466` n `168`; fx avg `-0.0748` n `6`; index avg `0.3268` n `27`; metal avg `0.098` n `20`; unknown avg `237.0691` n `966`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1338`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
