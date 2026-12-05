# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T07:22:27.486852+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.8616` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5795` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0014` n `13`; crypto_alt avg `0.4608` n `240`; crypto_major avg `0.5095` n `8`; equity avg `0.0576` n `169`; fx avg `-0.0015` n `6`; index avg `0.0037` n `27`; metal avg `-0.0027` n `21`; unknown avg `0.1671` n `1269`
- 1h: commodity avg `0.0149` n `13`; crypto_alt avg `0.1298` n `240`; crypto_major avg `0.4773` n `8`; equity avg `0.0316` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0082` n `21`; unknown avg `0.1444` n `1253`
- 4h: commodity avg `-0.0073` n `13`; crypto_alt avg `1.2071` n `240`; crypto_major avg `1.8225` n `8`; equity avg `0.243` n `169`; fx avg `-0.0314` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0391` n `21`; unknown avg `3.9983` n `1224`
- 24h: commodity avg `-0.6636` n `13`; crypto_alt avg `-10.1924` n `240`; crypto_major avg `-10.0789` n `8`; equity avg `-0.7619` n `169`; fx avg `0.0089` n `6`; index avg `-0.087` n `27`; metal avg `1.1993` n `21`; unknown avg `-0.7643` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
