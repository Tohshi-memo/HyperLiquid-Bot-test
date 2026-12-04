# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T19:52:35.291170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.4857` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.9537` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7059` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0198` n `13`; crypto_alt avg `-0.1134` n `240`; crypto_major avg `-0.0642` n `8`; equity avg `-0.0675` n `169`; fx avg `-0.0056` n `6`; index avg `-0.0063` n `27`; metal avg `0.0025` n `21`; unknown avg `0.5487` n `1269`
- 1h: commodity avg `-0.1194` n `13`; crypto_alt avg `0.0323` n `240`; crypto_major avg `-0.0989` n `8`; equity avg `0.1575` n `169`; fx avg `-0.0013` n `6`; index avg `0.0266` n `27`; metal avg `0.0813` n `21`; unknown avg `0.2125` n `1253`
- 4h: commodity avg `0.1373` n `13`; crypto_alt avg `-1.2735` n `240`; crypto_major avg `-1.679` n `8`; equity avg `0.8067` n `169`; fx avg `0.0006` n `6`; index avg `0.0269` n `27`; metal avg `0.2747` n `21`; unknown avg `4.0643` n `1231`
- 24h: commodity avg `-0.7462` n `13`; crypto_alt avg `-3.114` n `240`; crypto_major avg `-3.1504` n `8`; equity avg `-2.5951` n `169`; fx avg `0.0135` n `6`; index avg `-0.3562` n `27`; metal avg `0.0839` n `21`; unknown avg `33.9073` n `1089`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
