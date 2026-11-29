# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T01:07:24.605505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0819` n `13`; crypto_alt avg `0.0517` n `239`; crypto_major avg `0.0128` n `8`; equity avg `0.0038` n `168`; fx avg `0.0017` n `6`; index avg `0.0014` n `27`; metal avg `-0.0011` n `20`; unknown avg `0.7539` n `1250`
- 1h: commodity avg `-0.1218` n `13`; crypto_alt avg `-0.3827` n `239`; crypto_major avg `-0.3172` n `8`; equity avg `-0.0076` n `168`; fx avg `-0.0101` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0092` n `20`; unknown avg `159.2981` n `1256`
- 4h: commodity avg `0.0354` n `13`; crypto_alt avg `-0.1524` n `239`; crypto_major avg `-0.1367` n `8`; equity avg `0.0889` n `168`; fx avg `-0.0036` n `6`; index avg `0.0152` n `27`; metal avg `0.0119` n `20`; unknown avg `42.7842` n `1220`
- 24h: commodity avg `0.1321` n `13`; crypto_alt avg `-3.5565` n `239`; crypto_major avg `-1.5086` n `8`; equity avg `0.0982` n `168`; fx avg `-0.0162` n `6`; index avg `-0.0101` n `27`; metal avg `0.0369` n `20`; unknown avg `1.7633` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
