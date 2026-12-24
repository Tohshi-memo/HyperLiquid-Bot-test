# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T22:37:39.571847+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0245` n `13`; crypto_alt avg `0.1201` n `240`; crypto_major avg `-0.0012` n `8`; equity avg `0.0576` n `198`; fx avg `0.0056` n `6`; index avg `-0.0064` n `27`; metal avg `0.0003` n `21`; unknown avg `0.4687` n `1368`
- 1h: commodity avg `0.0149` n `13`; crypto_alt avg `0.984` n `240`; crypto_major avg `1.1595` n `8`; equity avg `0.2751` n `198`; fx avg `0.0082` n `6`; index avg `0.0056` n `27`; metal avg `0.024` n `21`; unknown avg `15.9853` n `1342`
- 4h: commodity avg `-0.0352` n `13`; crypto_alt avg `0.7338` n `240`; crypto_major avg `1.0646` n `8`; equity avg `0.3654` n `198`; fx avg `-0.0166` n `6`; index avg `0.0112` n `27`; metal avg `0.0231` n `21`; unknown avg `0.9491` n `1188`
- 24h: commodity avg `-0.5746` n `13`; crypto_alt avg `1.9196` n `240`; crypto_major avg `2.4132` n `8`; equity avg `0.3357` n `197`; fx avg `0.0709` n `6`; index avg `-0.0682` n `27`; metal avg `0.2719` n `21`; unknown avg `22.8662` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
