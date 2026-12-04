# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T02:37:35.057369+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.6412` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.5397` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.4539` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0759` n `13`; crypto_alt avg `-0.5223` n `240`; crypto_major avg `-0.6099` n `8`; equity avg `-1.2803` n `169`; fx avg `-0.0055` n `6`; index avg `-0.1225` n `27`; metal avg `-0.202` n `21`; unknown avg `0.7692` n `1265`
- 1h: commodity avg `-0.1411` n `13`; crypto_alt avg `-0.6538` n `240`; crypto_major avg `-1.1237` n `8`; equity avg `-1.9453` n `169`; fx avg `0.0239` n `6`; index avg `-0.1992` n `27`; metal avg `-0.3342` n `21`; unknown avg `171.8049` n `1249`
- 4h: commodity avg `-0.1112` n `13`; crypto_alt avg `-2.5344` n `240`; crypto_major avg `-2.7524` n `8`; equity avg `-1.738` n `169`; fx avg `-0.038` n `6`; index avg `-0.2127` n `27`; metal avg `-0.2985` n `21`; unknown avg `28.7733` n `1229`
- 24h: commodity avg `-0.4105` n `13`; crypto_alt avg `-3.5365` n `240`; crypto_major avg `-5.0086` n `8`; equity avg `0.6736` n `169`; fx avg `-0.0742` n `6`; index avg `-0.026` n `27`; metal avg `-0.0908` n `21`; unknown avg `419.8505` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
