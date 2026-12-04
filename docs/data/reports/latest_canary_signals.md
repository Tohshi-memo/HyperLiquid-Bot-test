# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T12:52:27.199873+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0801` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.5646` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0231` n `13`; crypto_alt avg `-0.1408` n `240`; crypto_major avg `-0.2671` n `8`; equity avg `-0.0337` n `169`; fx avg `0.0034` n `6`; index avg `0.0047` n `27`; metal avg `0.0426` n `21`; unknown avg `0.2757` n `1267`
- 1h: commodity avg `-0.0939` n `13`; crypto_alt avg `1.1191` n `240`; crypto_major avg `0.8452` n `8`; equity avg `0.3208` n `169`; fx avg `-0.0126` n `6`; index avg `0.0385` n `27`; metal avg `0.0449` n `21`; unknown avg `0.4552` n `1239`
- 4h: commodity avg `-0.3214` n `13`; crypto_alt avg `1.424` n `240`; crypto_major avg `1.7587` n `8`; equity avg `1.0529` n `169`; fx avg `-0.0292` n `6`; index avg `0.1225` n `27`; metal avg `0.1941` n `21`; unknown avg `1.6663` n `1219`
- 24h: commodity avg `-0.7643` n `13`; crypto_alt avg `1.8896` n `240`; crypto_major avg `3.0109` n `8`; equity avg `0.7455` n `169`; fx avg `-0.0285` n `6`; index avg `-0.0355` n `27`; metal avg `-0.8056` n `21`; unknown avg `155.0597` n `1092`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
