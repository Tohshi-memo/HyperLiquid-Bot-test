# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T10:37:36.475348+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.4449` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.9553` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0255` n `13`; crypto_alt avg `0.4205` n `240`; crypto_major avg `0.6709` n `8`; equity avg `0.1749` n `188`; fx avg `-0.0069` n `6`; index avg `0.0125` n `27`; metal avg `0.0452` n `21`; unknown avg `1.297` n `1296`
- 1h: commodity avg `0.0025` n `13`; crypto_alt avg `0.0074` n `240`; crypto_major avg `0.6879` n `8`; equity avg `-0.019` n `188`; fx avg `-0.0075` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0836` n `21`; unknown avg `0.1353` n `1278`
- 4h: commodity avg `0.4102` n `13`; crypto_alt avg `1.3515` n `240`; crypto_major avg `1.8167` n `8`; equity avg `-0.6282` n `188`; fx avg `0.024` n `6`; index avg `-0.0867` n `27`; metal avg `-0.1386` n `21`; unknown avg `1.1322` n `1226`
- 24h: commodity avg `0.7685` n `13`; crypto_alt avg `-0.9558` n `240`; crypto_major avg `0.0271` n `8`; equity avg `-3.0194` n `187`; fx avg `0.073` n `6`; index avg `-0.3086` n `27`; metal avg `-0.5186` n `21`; unknown avg `0.8249` n `978`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
