# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T05:07:28.942585+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.0471` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.8694` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.5585` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.041` n `13`; crypto_alt avg `-0.0966` n `240`; crypto_major avg `-0.3786` n `8`; equity avg `-0.3454` n `169`; fx avg `0.0212` n `6`; index avg `-0.0324` n `27`; metal avg `-0.0193` n `21`; unknown avg `0.2838` n `1245`
- 1h: commodity avg `-0.0909` n `13`; crypto_alt avg `-0.3243` n `240`; crypto_major avg `-0.8323` n `8`; equity avg `-0.3611` n `169`; fx avg `0.0252` n `6`; index avg `-0.0234` n `27`; metal avg `-0.1435` n `21`; unknown avg `0.359` n `1241`
- 4h: commodity avg `-0.2905` n `13`; crypto_alt avg `-1.7962` n `240`; crypto_major avg `-3.3376` n `8`; equity avg `-4.1078` n `169`; fx avg `0.0381` n `6`; index avg `-0.4682` n `27`; metal avg `-0.7791` n `21`; unknown avg `15.8805` n `1219`
- 24h: commodity avg `-0.5222` n `13`; crypto_alt avg `-3.7623` n `240`; crypto_major avg `-5.5567` n `8`; equity avg `-1.8618` n `169`; fx avg `-0.0467` n `6`; index avg `-0.3101` n `27`; metal avg `-0.4216` n `21`; unknown avg `466.0337` n `1012`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
