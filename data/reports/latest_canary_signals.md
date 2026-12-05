# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T09:22:32.465759+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.7666` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7623` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `-1.5697` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.551` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0002` n `13`; crypto_alt avg `-0.7824` n `240`; crypto_major avg `-1.2055` n `8`; equity avg `-0.3283` n `169`; fx avg `-0.0062` n `6`; index avg `-0.0346` n `27`; metal avg `-0.0157` n `21`; unknown avg `0.3147` n `1269`
- 1h: commodity avg `0.0318` n `13`; crypto_alt avg `-1.1904` n `240`; crypto_major avg `-1.5832` n `8`; equity avg `-0.3472` n `169`; fx avg `-0.0031` n `6`; index avg `-0.0322` n `27`; metal avg `-0.0135` n `21`; unknown avg `1.4235` n `1253`
- 4h: commodity avg `0.0392` n `13`; crypto_alt avg `-1.6319` n `240`; crypto_major avg `-1.7957` n `8`; equity avg `-0.3166` n `169`; fx avg `-0.0056` n `6`; index avg `-0.0291` n `27`; metal avg `-0.0334` n `21`; unknown avg `4.847` n `1198`
- 24h: commodity avg `-0.4332` n `13`; crypto_alt avg `-10.8566` n `240`; crypto_major avg `-10.5919` n `8`; equity avg `-1.2537` n `169`; fx avg `-0.0154` n `6`; index avg `-0.1246` n `27`; metal avg `1.0121` n `21`; unknown avg `188.81` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
