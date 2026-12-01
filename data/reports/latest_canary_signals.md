# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T03:22:28.540249+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5098` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0672` n `13`; crypto_alt avg `-0.2796` n `239`; crypto_major avg `-0.2543` n `8`; equity avg `-0.4781` n `168`; fx avg `-0.0016` n `6`; index avg `-0.0426` n `27`; metal avg `-0.0957` n `21`; unknown avg `0.5503` n `1265`
- 1h: commodity avg `0.1439` n `13`; crypto_alt avg `0.2731` n `239`; crypto_major avg `0.2315` n `8`; equity avg `0.2293` n `168`; fx avg `-0.021` n `6`; index avg `0.0361` n `27`; metal avg `0.0695` n `21`; unknown avg `1.117` n `1259`
- 4h: commodity avg `0.2033` n `13`; crypto_alt avg `1.4208` n `239`; crypto_major avg `1.3889` n `8`; equity avg `0.6304` n `168`; fx avg `0.0007` n `6`; index avg `0.1139` n `27`; metal avg `-0.1209` n `21`; unknown avg `1.4518` n `1217`
- 24h: commodity avg `-0.3078` n `13`; crypto_alt avg `2.3134` n `239`; crypto_major avg `1.4589` n `8`; equity avg `2.8158` n `168`; fx avg `-0.1836` n `6`; index avg `0.3134` n `27`; metal avg `-0.6175` n `21`; unknown avg `6.4031` n `1051`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0531`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0489`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0483`, n `668`, weak_sample_signal
