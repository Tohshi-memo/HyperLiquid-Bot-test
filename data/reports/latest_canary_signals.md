# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T15:07:29.467746+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.5756` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.3881` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.0141` n `239`; crypto_major avg `0.0868` n `8`; equity avg `-0.0129` n `168`; fx avg `-0.0075` n `6`; index avg `-0.006` n `27`; metal avg `-0.0058` n `20`; unknown avg `0.3338` n `1251`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `0.0864` n `239`; crypto_major avg `0.3489` n `8`; equity avg `0.1432` n `168`; fx avg `0.0054` n `6`; index avg `0.0043` n `27`; metal avg `0.0184` n `20`; unknown avg `0.2032` n `1243`
- 4h: commodity avg `-0.0603` n `13`; crypto_alt avg `2.2824` n `239`; crypto_major avg `2.5153` n `8`; equity avg `1.356` n `168`; fx avg `0.0215` n `6`; index avg `0.1481` n `27`; metal avg `0.1272` n `20`; unknown avg `162.9592` n `1238`
- 24h: commodity avg `0.0344` n `13`; crypto_alt avg `-0.1597` n `239`; crypto_major avg `1.2089` n `8`; equity avg `1.6407` n `168`; fx avg `0.0178` n `6`; index avg `0.1934` n `27`; metal avg `0.0484` n `20`; unknown avg `46.9896` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
