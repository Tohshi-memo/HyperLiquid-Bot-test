# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T14:52:35.147406+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0607` n `13`; crypto_alt avg `0.1517` n `240`; crypto_major avg `0.2447` n `8`; equity avg `-0.3248` n `206`; fx avg `-0.0255` n `6`; index avg `-0.0357` n `27`; metal avg `-0.005` n `21`; unknown avg `0.1484` n `1404`
- 1h: commodity avg `0.1158` n `13`; crypto_alt avg `0.0965` n `240`; crypto_major avg `0.3784` n `8`; equity avg `0.1499` n `206`; fx avg `-0.0183` n `6`; index avg `-0.0003` n `27`; metal avg `-0.1043` n `21`; unknown avg `1.9819` n `1384`
- 4h: commodity avg `-0.0286` n `13`; crypto_alt avg `0.2505` n `240`; crypto_major avg `0.1471` n `8`; equity avg `0.0268` n `206`; fx avg `-0.0211` n `6`; index avg `-0.0272` n `27`; metal avg `-0.2743` n `21`; unknown avg `0.5876` n `1363`
- 24h: commodity avg `-0.0286` n `13`; crypto_alt avg `1.1722` n `240`; crypto_major avg `-0.0764` n `8`; equity avg `0.9879` n `206`; fx avg `-0.0876` n `6`; index avg `0.0831` n `27`; metal avg `0.2297` n `21`; unknown avg `0.8721` n `1100`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
