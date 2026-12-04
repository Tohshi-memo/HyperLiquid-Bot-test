# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T15:52:30.141388+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.601` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0672` n `13`; crypto_alt avg `-0.2704` n `240`; crypto_major avg `-0.0571` n `8`; equity avg `0.1789` n `169`; fx avg `0.0024` n `6`; index avg `0.0045` n `27`; metal avg `-0.0065` n `21`; unknown avg `6.4469` n `1267`
- 1h: commodity avg `-0.204` n `13`; crypto_alt avg `-1.0146` n `240`; crypto_major avg `-0.741` n `8`; equity avg `-0.5919` n `169`; fx avg `0.0062` n `6`; index avg `-0.0326` n `27`; metal avg `0.0391` n `21`; unknown avg `0.123` n `1251`
- 4h: commodity avg `-0.3121` n `13`; crypto_alt avg `-0.9814` n `240`; crypto_major avg `-0.838` n `8`; equity avg `-0.7944` n `169`; fx avg `0.0111` n `6`; index avg `-0.0396` n `27`; metal avg `0.763` n `21`; unknown avg `48.8908` n `1237`
- 24h: commodity avg `-0.8516` n `13`; crypto_alt avg `-4.8063` n `240`; crypto_major avg `-4.5323` n `8`; equity avg `-3.27` n `169`; fx avg `-0.0158` n `6`; index avg `-0.3401` n `27`; metal avg `-0.0751` n `21`; unknown avg `154.9625` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
