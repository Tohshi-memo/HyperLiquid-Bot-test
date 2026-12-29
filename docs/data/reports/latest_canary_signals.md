# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T23:22:34.053333+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `-0.1514` n `240`; crypto_major avg `-0.1046` n `8`; equity avg `0.0244` n `206`; fx avg `0.0001` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0104` n `21`; unknown avg `-0.0192` n `1502`
- 1h: commodity avg `-0.0137` n `13`; crypto_alt avg `-0.3359` n `240`; crypto_major avg `-0.2903` n `8`; equity avg `-0.0031` n `206`; fx avg `-0.0187` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0457` n `21`; unknown avg `-0.0579` n `1460`
- 4h: commodity avg `0.0286` n `13`; crypto_alt avg `0.6199` n `240`; crypto_major avg `0.7053` n `8`; equity avg `-0.0544` n `206`; fx avg `-0.0161` n `6`; index avg `0.0008` n `27`; metal avg `0.0441` n `21`; unknown avg `0.2941` n `1244`
- 24h: commodity avg `-0.1542` n `13`; crypto_alt avg `0.0512` n `240`; crypto_major avg `-1.9231` n `8`; equity avg `-1.3227` n `206`; fx avg `-0.1986` n `6`; index avg `-0.1206` n `27`; metal avg `-0.2723` n `21`; unknown avg `1.5242` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1597`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
