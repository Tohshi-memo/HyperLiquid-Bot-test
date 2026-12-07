# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T05:37:37.533804+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.3772` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.8539` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0363` n `13`; crypto_alt avg `-0.0647` n `240`; crypto_major avg `-0.142` n `8`; equity avg `-0.0945` n `169`; fx avg `0.0084` n `6`; index avg `-0.0117` n `27`; metal avg `0.0058` n `21`; unknown avg `0.168` n `1266`
- 1h: commodity avg `-0.0101` n `13`; crypto_alt avg `0.6827` n `240`; crypto_major avg `0.6478` n `8`; equity avg `-0.0376` n `169`; fx avg `-0.0181` n `6`; index avg `-0.0176` n `27`; metal avg `-0.0369` n `21`; unknown avg `3.0423` n `1252`
- 4h: commodity avg `0.1166` n `13`; crypto_alt avg `1.2853` n `240`; crypto_major avg `1.7817` n `8`; equity avg `-0.5955` n `169`; fx avg `-0.0243` n `6`; index avg `-0.0529` n `27`; metal avg `-0.0722` n `21`; unknown avg `18.818` n `1231`
- 24h: commodity avg `0.2238` n `13`; crypto_alt avg `5.3809` n `240`; crypto_major avg `5.8223` n `8`; equity avg `-0.1184` n `169`; fx avg `-0.104` n `6`; index avg `0.0131` n `27`; metal avg `-0.0126` n `21`; unknown avg `313.5652` n `1013`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1579`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
