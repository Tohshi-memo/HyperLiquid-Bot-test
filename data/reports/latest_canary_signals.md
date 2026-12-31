# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T08:07:35.112616+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `-0.3578` n `240`; crypto_major avg `-0.4416` n `8`; equity avg `-0.1029` n `209`; fx avg `-0.0203` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0292` n `21`; unknown avg `0.3026` n `1437`
- 1h: commodity avg `-0.0733` n `13`; crypto_alt avg `0.0207` n `240`; crypto_major avg `-0.0574` n `8`; equity avg `-0.1928` n `209`; fx avg `-0.0423` n `6`; index avg `-0.0164` n `27`; metal avg `-0.1535` n `21`; unknown avg `1.3065` n `1437`
- 4h: commodity avg `-0.0302` n `13`; crypto_alt avg `-0.3435` n `240`; crypto_major avg `-0.3697` n `8`; equity avg `-0.663` n `209`; fx avg `-0.051` n `6`; index avg `-0.0629` n `27`; metal avg `-0.261` n `21`; unknown avg `5.2995` n `1404`
- 24h: commodity avg `0.2983` n `13`; crypto_alt avg `2.3533` n `240`; crypto_major avg `3.1476` n `8`; equity avg `-0.7442` n `209`; fx avg `-0.1976` n `6`; index avg `-0.1662` n `27`; metal avg `0.7348` n `21`; unknown avg `16.1484` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1633`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
