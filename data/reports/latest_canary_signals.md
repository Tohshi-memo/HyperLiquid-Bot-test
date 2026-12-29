# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T23:37:39.561575+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0473` n `13`; crypto_alt avg `0.0184` n `240`; crypto_major avg `-0.0152` n `8`; equity avg `-0.0289` n `206`; fx avg `-0.0021` n `6`; index avg `0.0033` n `27`; metal avg `-0.0248` n `21`; unknown avg `0.5695` n `1510`
- 1h: commodity avg `-0.0583` n `13`; crypto_alt avg `0.0072` n `240`; crypto_major avg `0.0992` n `8`; equity avg `0.0133` n `206`; fx avg `-0.0182` n `6`; index avg `0.0023` n `27`; metal avg `-0.0574` n `21`; unknown avg `-0.2071` n `1470`
- 4h: commodity avg `-0.0241` n `13`; crypto_alt avg `0.7307` n `240`; crypto_major avg `0.674` n `8`; equity avg `0.024` n `206`; fx avg `-0.0143` n `6`; index avg `0.0093` n `27`; metal avg `0.0591` n `21`; unknown avg `0.2496` n `1244`
- 24h: commodity avg `-0.3218` n `13`; crypto_alt avg `-0.1897` n `240`; crypto_major avg `-2.1439` n `8`; equity avg `-1.3922` n `206`; fx avg `-0.1972` n `6`; index avg `-0.1107` n `27`; metal avg `-0.3558` n `21`; unknown avg `1.3372` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1426`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
