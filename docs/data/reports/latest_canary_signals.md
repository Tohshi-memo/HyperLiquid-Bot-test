# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T11:07:27.641302+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0468` n `13`; crypto_alt avg `-0.0426` n `240`; crypto_major avg `-0.1726` n `8`; equity avg `-0.058` n `169`; fx avg `0.0005` n `6`; index avg `0.0002` n `27`; metal avg `-0.0288` n `21`; unknown avg `0.2041` n `1250`
- 1h: commodity avg `-0.0744` n `13`; crypto_alt avg `-0.4861` n `240`; crypto_major avg `-0.4842` n `8`; equity avg `-0.173` n `169`; fx avg `0.027` n `6`; index avg `-0.0007` n `27`; metal avg `-0.1312` n `21`; unknown avg `160.1248` n `1250`
- 4h: commodity avg `-0.253` n `13`; crypto_alt avg `-0.4472` n `240`; crypto_major avg `-0.6607` n `8`; equity avg `-0.3394` n `169`; fx avg `0.0095` n `6`; index avg `0.0034` n `27`; metal avg `-0.0803` n `21`; unknown avg `184.3999` n `1076`
- 24h: commodity avg `-0.0505` n `13`; crypto_alt avg `2.8985` n `240`; crypto_major avg `3.5018` n `8`; equity avg `-0.9024` n `169`; fx avg `-0.0546` n `6`; index avg `0.0135` n `27`; metal avg `-0.0916` n `21`; unknown avg `158.476` n `1021`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
