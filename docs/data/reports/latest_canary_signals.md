# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T22:22:32.006096+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.53` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.6329` n `13`; crypto_alt avg `-0.0692` n `240`; crypto_major avg `-0.1197` n `8`; equity avg `0.0064` n `206`; fx avg `0.0017` n `6`; index avg `0.0013` n `27`; metal avg `-0.0027` n `21`; unknown avg `0.2156` n `1398`
- 1h: commodity avg `0.0372` n `13`; crypto_alt avg `-0.1778` n `240`; crypto_major avg `-0.3728` n `8`; equity avg `-0.0441` n `206`; fx avg `-0.0005` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0284` n `21`; unknown avg `0.2441` n `1338`
- 4h: commodity avg `0.0637` n `13`; crypto_alt avg `0.2993` n `240`; crypto_major avg `0.2459` n `8`; equity avg `0.7186` n `206`; fx avg `0.026` n `6`; index avg `0.0617` n `27`; metal avg `0.0498` n `21`; unknown avg `1.0102` n `1176`
- 24h: commodity avg `-0.8017` n `13`; crypto_alt avg `-2.7663` n `240`; crypto_major avg `-2.411` n `8`; equity avg `-1.0781` n `206`; fx avg `0.0739` n `6`; index avg `-0.0607` n `27`; metal avg `-0.4467` n `21`; unknown avg `11.8334` n `933`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
