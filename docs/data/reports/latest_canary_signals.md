# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T06:07:34.744873+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.005` n `13`; crypto_alt avg `-0.0174` n `240`; crypto_major avg `0.0781` n `8`; equity avg `0.1731` n `170`; fx avg `-0.0146` n `6`; index avg `0.0217` n `27`; metal avg `0.0654` n `21`; unknown avg `-0.1702` n `1246`
- 1h: commodity avg `-0.0218` n `13`; crypto_alt avg `0.1143` n `240`; crypto_major avg `0.1329` n `8`; equity avg `0.3269` n `170`; fx avg `-0.0327` n `6`; index avg `0.0482` n `27`; metal avg `0.1333` n `21`; unknown avg `0.467` n `1246`
- 4h: commodity avg `0.1698` n `13`; crypto_alt avg `1.3449` n `240`; crypto_major avg `0.4085` n `8`; equity avg `0.5113` n `170`; fx avg `-0.0449` n `6`; index avg `0.0111` n `27`; metal avg `0.1871` n `21`; unknown avg `-0.242` n `1212`
- 24h: commodity avg `1.0437` n `13`; crypto_alt avg `1.7376` n `240`; crypto_major avg `0.8898` n `8`; equity avg `3.3854` n `170`; fx avg `-0.1676` n `6`; index avg `0.3016` n `27`; metal avg `0.3582` n `21`; unknown avg `1.9388` n `1079`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0414`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0312`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0302`, n `668`, weak_sample_signal
