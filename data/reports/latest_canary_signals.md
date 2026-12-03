# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T21:37:35.039414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `1.9276` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.6024` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0005` n `13`; crypto_alt avg `-0.4862` n `240`; crypto_major avg `-0.5552` n `8`; equity avg `-0.1341` n `169`; fx avg `-0.003` n `6`; index avg `-0.0129` n `27`; metal avg `-0.0248` n `21`; unknown avg `2.7073` n `1265`
- 1h: commodity avg `0.0259` n `13`; crypto_alt avg `1.751` n `240`; crypto_major avg `1.8358` n `8`; equity avg `0.2334` n `169`; fx avg `0.0067` n `6`; index avg `0.0397` n `27`; metal avg `-0.0918` n `21`; unknown avg `260.5133` n `1241`
- 4h: commodity avg `-0.034` n `13`; crypto_alt avg `0.6888` n `240`; crypto_major avg `0.8675` n `8`; equity avg `-0.096` n `169`; fx avg `-0.004` n `6`; index avg `0.0263` n `27`; metal avg `-0.1264` n `21`; unknown avg `144.7624` n `1223`
- 24h: commodity avg `-0.4448` n `13`; crypto_alt avg `-1.9931` n `240`; crypto_major avg `-4.1332` n `8`; equity avg `2.9309` n `169`; fx avg `-0.1797` n `6`; index avg `0.28` n `27`; metal avg `0.391` n `21`; unknown avg `166.6626` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
