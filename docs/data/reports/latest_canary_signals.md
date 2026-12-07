# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T02:52:24.962852+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.3612` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5661` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `-0.0212` n `240`; crypto_major avg `0.0169` n `8`; equity avg `-0.0186` n `169`; fx avg `0.0015` n `6`; index avg `0.005` n `27`; metal avg `0.0276` n `21`; unknown avg `20.9913` n `1270`
- 1h: commodity avg `0.1189` n `13`; crypto_alt avg `0.7736` n `240`; crypto_major avg `1.1646` n `8`; equity avg `0.0158` n `169`; fx avg `0.0163` n `6`; index avg `0.028` n `27`; metal avg `0.064` n `21`; unknown avg `0.1316` n `1254`
- 4h: commodity avg `0.2685` n `13`; crypto_alt avg `1.1692` n `240`; crypto_major avg `1.4901` n `8`; equity avg `-0.8711` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0804` n `27`; metal avg `-0.076` n `21`; unknown avg `1.2839` n `1223`
- 24h: commodity avg `0.2218` n `13`; crypto_alt avg `4.3291` n `240`; crypto_major avg `5.2494` n `8`; equity avg `0.3406` n `169`; fx avg `-0.0571` n `6`; index avg `0.0749` n `27`; metal avg `0.0642` n `21`; unknown avg `304.3375` n `1021`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1624`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1314`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
