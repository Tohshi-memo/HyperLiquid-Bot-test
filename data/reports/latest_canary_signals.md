# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T11:22:27.903601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2407` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0075` n `13`; crypto_alt avg `0.0285` n `239`; crypto_major avg `0.076` n `8`; equity avg `0.0064` n `168`; fx avg `0.0044` n `6`; index avg `-0.0013` n `27`; metal avg `0.0142` n `20`; unknown avg `-0.2667` n `1264`
- 1h: commodity avg `0.0398` n `13`; crypto_alt avg `0.1889` n `239`; crypto_major avg `0.6334` n `8`; equity avg `0.1748` n `168`; fx avg `0.0033` n `6`; index avg `0.0159` n `27`; metal avg `0.0283` n `20`; unknown avg `160.1454` n `1256`
- 4h: commodity avg `-0.0201` n `13`; crypto_alt avg `-1.2291` n `239`; crypto_major avg `-1.3004` n `8`; equity avg `-0.5814` n `168`; fx avg `0.0029` n `6`; index avg `-0.0597` n `27`; metal avg `-0.0936` n `20`; unknown avg `282.6556` n `1158`
- 24h: commodity avg `0.1054` n `13`; crypto_alt avg `-2.905` n `239`; crypto_major avg `-1.0911` n `8`; equity avg `0.1812` n `168`; fx avg `0.0027` n `6`; index avg `0.0419` n `27`; metal avg `-0.0838` n `20`; unknown avg `47.6604` n `1073`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1427`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
