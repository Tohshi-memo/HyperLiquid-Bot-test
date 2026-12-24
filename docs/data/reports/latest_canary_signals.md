# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T23:52:30.640535+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7894` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `0.0483` n `240`; crypto_major avg `0.0974` n `8`; equity avg `-0.0128` n `198`; fx avg `-0.0003` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0083` n `21`; unknown avg `1.2828` n `1368`
- 1h: commodity avg `0.0206` n `13`; crypto_alt avg `0.2922` n `240`; crypto_major avg `0.2885` n `8`; equity avg `0.0528` n `198`; fx avg `0.0013` n `6`; index avg `-0.0003` n `27`; metal avg `0.0069` n `21`; unknown avg `-0.7604` n `1348`
- 4h: commodity avg `0.0044` n `13`; crypto_alt avg `1.4067` n `240`; crypto_major avg `1.8074` n `8`; equity avg `0.3859` n `198`; fx avg `-0.0023` n `6`; index avg `0.0114` n `27`; metal avg `0.018` n `21`; unknown avg `1.5478` n `1186`
- 24h: commodity avg `-0.5204` n `13`; crypto_alt avg `2.1947` n `240`; crypto_major avg `2.7404` n `8`; equity avg `0.444` n `197`; fx avg `0.0716` n `6`; index avg `-0.0483` n `27`; metal avg `0.3246` n `21`; unknown avg `0.7223` n `1095`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
