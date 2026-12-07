# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T14:22:28.602771+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.7032` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.5282` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.4828` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0312` n `13`; crypto_alt avg `0.0628` n `240`; crypto_major avg `0.1815` n `8`; equity avg `0.0075` n `169`; fx avg `0.0043` n `6`; index avg `0.0113` n `27`; metal avg `0.027` n `21`; unknown avg `3.8907` n `1268`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `0.1489` n `240`; crypto_major avg `-0.1207` n `8`; equity avg `0.124` n `169`; fx avg `-0.0024` n `6`; index avg `0.016` n `27`; metal avg `-0.0372` n `21`; unknown avg `380.2143` n `1256`
- 4h: commodity avg `-0.2791` n `13`; crypto_alt avg `-1.5249` n `240`; crypto_major avg `-2.8073` n `8`; equity avg `-1.3758` n `169`; fx avg `0.0076` n `6`; index avg `-0.1041` n `27`; metal avg `-0.3245` n `21`; unknown avg `0.4936` n `1244`
- 24h: commodity avg `-0.3193` n `13`; crypto_alt avg `0.6611` n `240`; crypto_major avg `0.2653` n `8`; equity avg `-2.3128` n `169`; fx avg `-0.0705` n `6`; index avg `-0.1311` n `27`; metal avg `-0.2911` n `21`; unknown avg `1.5714` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
