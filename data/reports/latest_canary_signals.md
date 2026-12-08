# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T12:22:28.022643+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0262` n `13`; crypto_alt avg `0.2234` n `240`; crypto_major avg `0.2524` n `8`; equity avg `0.1572` n `169`; fx avg `-0.0116` n `6`; index avg `0.0224` n `27`; metal avg `-0.0602` n `21`; unknown avg `0.2275` n `1252`
- 1h: commodity avg `-0.1533` n `13`; crypto_alt avg `-0.0195` n `240`; crypto_major avg `0.1269` n `8`; equity avg `0.0276` n `169`; fx avg `-0.0486` n `6`; index avg `0.0332` n `27`; metal avg `-0.1305` n `21`; unknown avg `2.2436` n `1242`
- 4h: commodity avg `-0.1133` n `13`; crypto_alt avg `0.8875` n `240`; crypto_major avg `1.1431` n `8`; equity avg `-0.0359` n `169`; fx avg `-0.0767` n `6`; index avg `0.0248` n `27`; metal avg `-0.19` n `21`; unknown avg `0.8472` n `1244`
- 24h: commodity avg `-0.4978` n `13`; crypto_alt avg `1.8456` n `240`; crypto_major avg `-0.4833` n `8`; equity avg `3.7332` n `169`; fx avg `0.0615` n `6`; index avg `0.1026` n `27`; metal avg `-0.1161` n `21`; unknown avg `11.9422` n `1136`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
