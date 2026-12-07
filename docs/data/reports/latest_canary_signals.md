# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T07:37:30.142548+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8065` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7891` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0572` n `13`; crypto_alt avg `-0.1313` n `240`; crypto_major avg `0.017` n `8`; equity avg `0.1534` n `169`; fx avg `-0.0052` n `6`; index avg `0.0223` n `27`; metal avg `0.0214` n `21`; unknown avg `157.4474` n `1272`
- 1h: commodity avg `-0.0892` n `13`; crypto_alt avg `0.0642` n `240`; crypto_major avg `0.1655` n `8`; equity avg `0.3671` n `169`; fx avg `0.0042` n `6`; index avg `0.0501` n `27`; metal avg `-0.0279` n `21`; unknown avg `18.6307` n `1256`
- 4h: commodity avg `-0.1266` n `13`; crypto_alt avg `1.1111` n `240`; crypto_major avg `1.7615` n `8`; equity avg `-0.0276` n `169`; fx avg `-0.0229` n `6`; index avg `0.0152` n `27`; metal avg `-0.045` n `21`; unknown avg `3.3312` n `1208`
- 24h: commodity avg `0.0948` n `13`; crypto_alt avg `5.0713` n `240`; crypto_major avg `5.8516` n `8`; equity avg `0.0993` n `169`; fx avg `-0.0984` n `6`; index avg `0.0716` n `27`; metal avg `0.0321` n `21`; unknown avg `464.4601` n `1017`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
