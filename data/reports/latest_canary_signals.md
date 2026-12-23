# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T02:22:34.287590+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.7477` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.6335` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.5047` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.6172` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0956` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.003` n `13`; crypto_alt avg `-0.0874` n `240`; crypto_major avg `-0.0702` n `8`; equity avg `-0.1483` n `188`; fx avg `-0.0082` n `6`; index avg `-0.0201` n `27`; metal avg `0.0237` n `21`; unknown avg `-0.198` n `1366`
- 1h: commodity avg `-0.047` n `13`; crypto_alt avg `-0.7804` n `240`; crypto_major avg `-1.2075` n `8`; equity avg `-1.0101` n `188`; fx avg `0.0287` n `6`; index avg `-0.1119` n `27`; metal avg `0.0544` n `21`; unknown avg `0.3255` n `1352`
- 4h: commodity avg `-0.2021` n `13`; crypto_alt avg `-2.8005` n `240`; crypto_major avg `-3.7068` n `8`; equity avg `-1.0896` n `188`; fx avg `0.0154` n `6`; index avg `-0.0733` n `27`; metal avg `0.0409` n `21`; unknown avg `0.8144` n `1336`
- 24h: commodity avg `0.5693` n `13`; crypto_alt avg `0.9843` n `240`; crypto_major avg `2.0084` n `8`; equity avg `-2.658` n `188`; fx avg `0.0475` n `6`; index avg `-0.1869` n `27`; metal avg `-0.1291` n `21`; unknown avg `4.0257` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
