# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T19:22:27.825019+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.8161` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.9026` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5794` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0492` n `13`; crypto_alt avg `0.1134` n `240`; crypto_major avg `-0.0694` n `8`; equity avg `0.2129` n `169`; fx avg `0.0024` n `6`; index avg `0.0242` n `27`; metal avg `0.0733` n `21`; unknown avg `-0.4853` n `1267`
- 1h: commodity avg `0.0875` n `13`; crypto_alt avg `-0.1305` n `240`; crypto_major avg `0.0041` n `8`; equity avg `0.3454` n `169`; fx avg `0.0031` n `6`; index avg `0.0384` n `27`; metal avg `0.1728` n `21`; unknown avg `-0.5786` n `1245`
- 4h: commodity avg `0.1256` n `13`; crypto_alt avg `-1.4214` n `240`; crypto_major avg `-1.5161` n `8`; equity avg `1.3` n `169`; fx avg `0.0099` n `6`; index avg `0.0633` n `27`; metal avg `0.3865` n `21`; unknown avg `170.5884` n `1231`
- 24h: commodity avg `-0.798` n `13`; crypto_alt avg `-2.9355` n `240`; crypto_major avg `-3.0817` n `8`; equity avg `-2.7175` n `169`; fx avg `0.0053` n `6`; index avg `-0.3743` n `27`; metal avg `0.1228` n `21`; unknown avg `33.9233` n `1089`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
