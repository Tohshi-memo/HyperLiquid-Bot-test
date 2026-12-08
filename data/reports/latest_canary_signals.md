# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T18:22:50.997495+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `1.5984` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0` n `13`; crypto_alt avg `0.0927` n `240`; crypto_major avg `-0.1335` n `8`; equity avg `-0.1211` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0084` n `27`; metal avg `0.0401` n `21`; unknown avg `0.8848` n `1269`
- 1h: commodity avg `0.0508` n `13`; crypto_alt avg `1.1409` n `240`; crypto_major avg `1.6046` n `8`; equity avg `0.5608` n `169`; fx avg `0.0006` n `6`; index avg `0.0431` n `27`; metal avg `0.0062` n `21`; unknown avg `1.9158` n `1258`
- 4h: commodity avg `0.0772` n `13`; crypto_alt avg `-0.3213` n `240`; crypto_major avg `0.1168` n `8`; equity avg `-0.4692` n `169`; fx avg `0.028` n `6`; index avg `-0.0274` n `27`; metal avg `-0.0253` n `21`; unknown avg `2.5922` n `1242`
- 24h: commodity avg `-0.0206` n `13`; crypto_alt avg `0.9444` n `240`; crypto_major avg `-0.7868` n `8`; equity avg `4.2323` n `169`; fx avg `0.1278` n `6`; index avg `0.1101` n `27`; metal avg `-0.0102` n `21`; unknown avg `11.0045` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
