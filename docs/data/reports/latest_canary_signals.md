# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T04:22:23.517874+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0102` n `13`; crypto_alt avg `-0.2096` n `239`; crypto_major avg `-0.2182` n `8`; equity avg `0.137` n `168`; fx avg `-0.0327` n `6`; index avg `0.0112` n `27`; metal avg `-0.0285` n `21`; unknown avg `0.5337` n `1259`
- 1h: commodity avg `0.0539` n `13`; crypto_alt avg `-0.5371` n `239`; crypto_major avg `-0.3673` n `8`; equity avg `0.2656` n `168`; fx avg `-0.0503` n `6`; index avg `0.0321` n `27`; metal avg `-0.0279` n `21`; unknown avg `160.2394` n `1259`
- 4h: commodity avg `0.2709` n `13`; crypto_alt avg `0.1022` n `239`; crypto_major avg `0.7102` n `8`; equity avg `0.7517` n `168`; fx avg `-0.1409` n `6`; index avg `0.1098` n `27`; metal avg `-0.0267` n `21`; unknown avg `166.2568` n `1237`
- 24h: commodity avg `0.1076` n `13`; crypto_alt avg `0.7572` n `239`; crypto_major avg `2.1363` n `8`; equity avg `2.0549` n `168`; fx avg `-0.1088` n `6`; index avg `0.2771` n `27`; metal avg `0.1001` n `20`; unknown avg `185.2977` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
