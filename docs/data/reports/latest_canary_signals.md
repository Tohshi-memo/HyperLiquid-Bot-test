# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T07:07:32.540005+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0956` n `13`; crypto_alt avg `-0.0412` n `240`; crypto_major avg `-0.094` n `8`; equity avg `-0.1182` n `206`; fx avg `-0.0137` n `6`; index avg `-0.0159` n `27`; metal avg `-0.0184` n `21`; unknown avg `0.6785` n `1482`
- 1h: commodity avg `-0.1157` n `13`; crypto_alt avg `-0.3487` n `240`; crypto_major avg `-0.3884` n `8`; equity avg `-0.2039` n `206`; fx avg `-0.0397` n `6`; index avg `-0.0299` n `27`; metal avg `-0.0209` n `21`; unknown avg `110.2423` n `1480`
- 4h: commodity avg `-0.4042` n `13`; crypto_alt avg `0.9777` n `240`; crypto_major avg `0.6109` n `8`; equity avg `0.1322` n `206`; fx avg `-0.0973` n `6`; index avg `0.0115` n `27`; metal avg `0.1209` n `21`; unknown avg `0.4754` n `1426`
- 24h: commodity avg `-0.9009` n `13`; crypto_alt avg `0.4922` n `240`; crypto_major avg `-1.2824` n `8`; equity avg `-1.3584` n `206`; fx avg `-0.1461` n `6`; index avg `-0.094` n `27`; metal avg `-0.4926` n `21`; unknown avg `1.4801` n `1078`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1615`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
