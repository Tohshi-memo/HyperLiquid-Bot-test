# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T19:37:35.306364+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.7294` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.939` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7111` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `-0.0939` n `240`; crypto_major avg `-0.1464` n `8`; equity avg `0.0316` n `169`; fx avg `0.0023` n `6`; index avg `0.0082` n `27`; metal avg `-0.027` n `21`; unknown avg `0.1332` n `1269`
- 1h: commodity avg `-0.0341` n `13`; crypto_alt avg `-0.3103` n `240`; crypto_major avg `-0.2678` n `8`; equity avg `0.2411` n `169`; fx avg `0.0091` n `6`; index avg `0.0333` n `27`; metal avg `0.1104` n `21`; unknown avg `-0.3516` n `1245`
- 4h: commodity avg `0.0908` n `13`; crypto_alt avg `-1.4291` n `240`; crypto_major avg `-1.6734` n `8`; equity avg `1.056` n `169`; fx avg `0.0085` n `6`; index avg `0.0377` n `27`; metal avg `0.2656` n `21`; unknown avg `3.6582` n `1227`
- 24h: commodity avg `-0.7297` n `13`; crypto_alt avg `-2.6036` n `240`; crypto_major avg `-2.6879` n `8`; equity avg `-2.5625` n `169`; fx avg `0.0202` n `6`; index avg `-0.3557` n `27`; metal avg `0.1039` n `21`; unknown avg `33.1876` n `1089`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
