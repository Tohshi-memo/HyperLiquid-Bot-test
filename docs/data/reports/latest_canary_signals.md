# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T09:07:30.393965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0684` n `13`; crypto_alt avg `0.185` n `240`; crypto_major avg `0.0342` n `8`; equity avg `0.0814` n `206`; fx avg `0.0114` n `6`; index avg `0.0039` n `27`; metal avg `0.0002` n `21`; unknown avg `0.0826` n `1484`
- 1h: commodity avg `-0.0965` n `13`; crypto_alt avg `0.4985` n `240`; crypto_major avg `0.3357` n `8`; equity avg `0.1533` n `206`; fx avg `-0.0587` n `6`; index avg `0.0102` n `27`; metal avg `-0.0981` n `21`; unknown avg `0.4028` n `1486`
- 4h: commodity avg `-0.2745` n `13`; crypto_alt avg `1.4176` n `240`; crypto_major avg `0.7275` n `8`; equity avg `0.0884` n `206`; fx avg `-0.0773` n `6`; index avg `-0.0366` n `27`; metal avg `-0.0293` n `21`; unknown avg `117.3269` n `1404`
- 24h: commodity avg `-0.9832` n `13`; crypto_alt avg `1.62` n `240`; crypto_major avg `-0.4847` n `8`; equity avg `-1.1541` n `206`; fx avg `-0.2179` n `6`; index avg `-0.0816` n `27`; metal avg `-0.7816` n `21`; unknown avg `1.2806` n `1071`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1698`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1589`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
