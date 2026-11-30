# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T13:22:38.794306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0199` n `13`; crypto_alt avg `0.0483` n `239`; crypto_major avg `0.1317` n `8`; equity avg `-0.1503` n `168`; fx avg `-0.0286` n `6`; index avg `-0.021` n `27`; metal avg `-0.0476` n `21`; unknown avg `-0.0186` n `1265`
- 1h: commodity avg `0.0987` n `13`; crypto_alt avg `0.1516` n `239`; crypto_major avg `0.5468` n `8`; equity avg `-0.0333` n `168`; fx avg `-0.0294` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0488` n `21`; unknown avg `10.3274` n `1261`
- 4h: commodity avg `-0.0565` n `13`; crypto_alt avg `0.2349` n `239`; crypto_major avg `0.1112` n `8`; equity avg `-0.3243` n `168`; fx avg `-0.0555` n `6`; index avg `-0.0137` n `27`; metal avg `-0.1518` n `21`; unknown avg `103.5252` n `1207`
- 24h: commodity avg `0.1263` n `13`; crypto_alt avg `0.5378` n `239`; crypto_major avg `0.6499` n `8`; equity avg `1.3703` n `168`; fx avg `-0.157` n `6`; index avg `0.2441` n `27`; metal avg `-0.1703` n `20`; unknown avg `1.4287` n `1023`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
