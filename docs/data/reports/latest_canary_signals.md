# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T15:22:36.668457+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0978` n `13`; crypto_alt avg `-0.0093` n `240`; crypto_major avg `-0.3726` n `8`; equity avg `-0.2533` n `206`; fx avg `0.0102` n `6`; index avg `-0.0272` n `27`; metal avg `-0.0966` n `21`; unknown avg `6.3339` n `1412`
- 1h: commodity avg `0.0959` n `13`; crypto_alt avg `-0.2765` n `240`; crypto_major avg `-0.4418` n `8`; equity avg `-0.3364` n `206`; fx avg `-0.0129` n `6`; index avg `-0.0418` n `27`; metal avg `-0.2509` n `21`; unknown avg `2.4106` n `1380`
- 4h: commodity avg `0.0389` n `13`; crypto_alt avg `-0.1866` n `240`; crypto_major avg `-0.4355` n `8`; equity avg `-0.1748` n `206`; fx avg `-0.0097` n `6`; index avg `-0.0331` n `27`; metal avg `-0.2946` n `21`; unknown avg `2.3193` n `1365`
- 24h: commodity avg `0.1323` n `13`; crypto_alt avg `0.5951` n `240`; crypto_major avg `-0.9166` n `8`; equity avg `0.2891` n `206`; fx avg `-0.0516` n `6`; index avg `0.0073` n `27`; metal avg `0.0389` n `21`; unknown avg `54.6462` n `1100`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
