# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T23:37:31.786770+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.04` n `13`; crypto_alt avg `-0.048` n `240`; crypto_major avg `0.0756` n `8`; equity avg `0.0996` n `169`; fx avg `0.001` n `6`; index avg `0.0163` n `27`; metal avg `0.0547` n `21`; unknown avg `-0.1171` n `1273`
- 1h: commodity avg `0.0659` n `13`; crypto_alt avg `0.0531` n `240`; crypto_major avg `-0.0083` n `8`; equity avg `0.0481` n `169`; fx avg `-0.0099` n `6`; index avg `0.0331` n `27`; metal avg `0.0539` n `21`; unknown avg `-0.5433` n `1245`
- 4h: commodity avg `0.0349` n `13`; crypto_alt avg `-0.4332` n `240`; crypto_major avg `-0.2459` n `8`; equity avg `-0.0232` n `169`; fx avg `0.0189` n `6`; index avg `0.0311` n `27`; metal avg `0.0228` n `21`; unknown avg `-0.2589` n `1185`
- 24h: commodity avg `0.0336` n `13`; crypto_alt avg `0.2448` n `240`; crypto_major avg `1.1216` n `8`; equity avg `0.3169` n `169`; fx avg `0.02` n `6`; index avg `0.0789` n `27`; metal avg `0.0757` n `21`; unknown avg `1.0206` n `1046`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1443`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1332`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
