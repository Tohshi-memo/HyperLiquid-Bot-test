# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T15:22:37.411020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.0317` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.961` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.4588` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0594` n `13`; crypto_alt avg `-0.3476` n `240`; crypto_major avg `-0.3433` n `8`; equity avg `-0.3604` n `169`; fx avg `0.0066` n `6`; index avg `-0.02` n `27`; metal avg `-0.0759` n `21`; unknown avg `-0.1582` n `1270`
- 1h: commodity avg `0.0538` n `13`; crypto_alt avg `-1.2519` n `240`; crypto_major avg `-1.5004` n `8`; equity avg `-1.0345` n `169`; fx avg `-0.0087` n `6`; index avg `-0.0416` n `27`; metal avg `-0.0075` n `21`; unknown avg `1.0817` n `1258`
- 4h: commodity avg `-0.1233` n `13`; crypto_alt avg `-1.556` n `240`; crypto_major avg `-2.1094` n `8`; equity avg `-1.595` n `169`; fx avg `-0.0076` n `6`; index avg `-0.0777` n `27`; metal avg `-0.1484` n `21`; unknown avg `1.508` n `1244`
- 24h: commodity avg `-0.3721` n `13`; crypto_alt avg `0.3935` n `240`; crypto_major avg `-2.0442` n `8`; equity avg `2.7522` n `169`; fx avg `0.0989` n `6`; index avg `0.0355` n `27`; metal avg `-0.1464` n `21`; unknown avg `9.8875` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
