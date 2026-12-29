# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T23:52:31.497015+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.005` n `13`; crypto_alt avg `-0.0471` n `240`; crypto_major avg `-0.0938` n `8`; equity avg `-0.0386` n `206`; fx avg `0.0027` n `6`; index avg `-0.0137` n `27`; metal avg `0.0184` n `21`; unknown avg `2.9779` n `1500`
- 1h: commodity avg `-0.0511` n `13`; crypto_alt avg `-0.0303` n `240`; crypto_major avg `-0.1038` n `8`; equity avg `0.0441` n `206`; fx avg `-0.0153` n `6`; index avg `-0.0054` n `27`; metal avg `-0.042` n `21`; unknown avg `-0.3098` n `1462`
- 4h: commodity avg `0.008` n `13`; crypto_alt avg `0.5803` n `240`; crypto_major avg `0.5469` n `8`; equity avg `-0.0851` n `206`; fx avg `-0.0122` n `6`; index avg `-0.0126` n `27`; metal avg `0.0338` n `21`; unknown avg `-0.0795` n `1236`
- 24h: commodity avg `-0.3315` n `13`; crypto_alt avg `-0.5893` n `240`; crypto_major avg `-2.4489` n `8`; equity avg `-1.3888` n `206`; fx avg `-0.2022` n `6`; index avg `-0.1043` n `27`; metal avg `-0.3187` n `21`; unknown avg `0.4744` n `1096`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
