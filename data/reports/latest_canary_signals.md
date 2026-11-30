# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T12:52:27.454444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0287` n `13`; crypto_alt avg `0.4446` n `239`; crypto_major avg `0.4702` n `8`; equity avg `0.155` n `168`; fx avg `0.0193` n `6`; index avg `0.0147` n `27`; metal avg `0.0337` n `21`; unknown avg `1.6473` n `1265`
- 1h: commodity avg `-0.0696` n `13`; crypto_alt avg `0.4018` n `239`; crypto_major avg `0.4739` n `8`; equity avg `0.154` n `168`; fx avg `0.003` n `6`; index avg `0.0355` n `27`; metal avg `0.0053` n `21`; unknown avg `1.3898` n `1249`
- 4h: commodity avg `-0.0993` n `13`; crypto_alt avg `0.4178` n `239`; crypto_major avg `0.2445` n `8`; equity avg `-0.1067` n `168`; fx avg `-0.011` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0416` n `21`; unknown avg `150.4973` n `1205`
- 24h: commodity avg `0.0248` n `13`; crypto_alt avg `2.022` n `239`; crypto_major avg `2.2924` n `8`; equity avg `1.9076` n `168`; fx avg `-0.1307` n `6`; index avg `0.291` n `27`; metal avg `-0.0562` n `20`; unknown avg `7.9777` n `1023`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0607`, n `668`, weak_sample_signal
