# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T12:37:26.533767+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0278` n `13`; crypto_alt avg `-0.1532` n `240`; crypto_major avg `-0.2242` n `8`; equity avg `-0.1032` n `169`; fx avg `-0.0086` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0389` n `21`; unknown avg `0.1939` n `1272`
- 1h: commodity avg `-0.1048` n `13`; crypto_alt avg `-0.0577` n `240`; crypto_major avg `-0.158` n `8`; equity avg `-0.2071` n `169`; fx avg `-0.0415` n `6`; index avg `-0.0007` n `27`; metal avg `-0.1442` n `21`; unknown avg `1.7956` n `1242`
- 4h: commodity avg `-0.0109` n `13`; crypto_alt avg `0.6459` n `240`; crypto_major avg `0.9068` n `8`; equity avg `-0.2174` n `169`; fx avg `-0.0632` n `6`; index avg `0.009` n `27`; metal avg `-0.2445` n `21`; unknown avg `0.3592` n `1242`
- 24h: commodity avg `-0.4881` n `13`; crypto_alt avg `1.7488` n `240`; crypto_major avg `-0.5965` n `8`; equity avg `3.7731` n `169`; fx avg `0.0471` n `6`; index avg `0.0939` n `27`; metal avg `-0.1496` n `21`; unknown avg `11.4571` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
