# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T10:22:25.817411+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0119` n `13`; crypto_alt avg `-0.015` n `240`; crypto_major avg `-0.0759` n `8`; equity avg `-0.0173` n `169`; fx avg `0.0` n `6`; index avg `0.0001` n `27`; metal avg `0.0054` n `21`; unknown avg `0.7557` n `1276`
- 1h: commodity avg `0.0195` n `13`; crypto_alt avg `-0.1829` n `240`; crypto_major avg `-0.451` n `8`; equity avg `-0.1971` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0158` n `27`; metal avg `-0.005` n `21`; unknown avg `0.908` n `1260`
- 4h: commodity avg `-0.0111` n `13`; crypto_alt avg `-0.4778` n `240`; crypto_major avg `-0.8174` n `8`; equity avg `-0.1397` n `169`; fx avg `-0.0082` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0083` n `21`; unknown avg `1.081` n `1222`
- 24h: commodity avg `0.0483` n `13`; crypto_alt avg `0.638` n `240`; crypto_major avg `0.6704` n `8`; equity avg `0.4202` n `169`; fx avg `0.0134` n `6`; index avg `0.0355` n `27`; metal avg `0.0405` n `21`; unknown avg `112.3623` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
