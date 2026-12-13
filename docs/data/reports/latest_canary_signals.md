# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T10:07:25.429509+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0007` n `13`; crypto_alt avg `-0.111` n `240`; crypto_major avg `-0.2856` n `8`; equity avg `-0.1158` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0096` n `21`; unknown avg `0.0726` n `1260`
- 1h: commodity avg `0.0076` n `13`; crypto_alt avg `-0.2261` n `240`; crypto_major avg `-0.3559` n `8`; equity avg `-0.2116` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0142` n `27`; metal avg `-0.0113` n `21`; unknown avg `0.2261` n `1262`
- 4h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.4532` n `240`; crypto_major avg `-0.5599` n `8`; equity avg `-0.1041` n `169`; fx avg `-0.0082` n `6`; index avg `0.0072` n `27`; metal avg `-0.0189` n `21`; unknown avg `163.7401` n `1222`
- 24h: commodity avg `0.0977` n `13`; crypto_alt avg `0.7278` n `240`; crypto_major avg `0.8116` n `8`; equity avg `0.4406` n `169`; fx avg `0.0082` n `6`; index avg `0.0322` n `27`; metal avg `0.031` n `21`; unknown avg `112.2399` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
