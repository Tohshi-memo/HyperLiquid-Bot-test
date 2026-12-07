# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T12:52:27.343441+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.5085` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.1683` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.1431` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.1147` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0763` n `13`; crypto_alt avg `-0.5883` n `240`; crypto_major avg `-0.7167` n `8`; equity avg `-0.4563` n `169`; fx avg `-0.0226` n `6`; index avg `-0.0405` n `27`; metal avg `-0.0655` n `21`; unknown avg `0.2021` n `1268`
- 1h: commodity avg `-0.0679` n `13`; crypto_alt avg `-0.8866` n `240`; crypto_major avg `-1.2267` n `8`; equity avg `-1.2933` n `169`; fx avg `-0.0379` n `6`; index avg `-0.112` n `27`; metal avg `-0.1508` n `21`; unknown avg `160.9586` n `1242`
- 4h: commodity avg `-0.4544` n `13`; crypto_alt avg `-1.7207` n `240`; crypto_major avg `-2.5975` n `8`; equity avg `-1.5125` n `169`; fx avg `-0.0105` n `6`; index avg `-0.089` n `27`; metal avg `-0.4292` n `21`; unknown avg `0.6639` n `1242`
- 24h: commodity avg `-0.3246` n `13`; crypto_alt avg `-0.3055` n `240`; crypto_major avg `-0.5158` n `8`; equity avg `-2.0608` n `169`; fx avg `-0.0774` n `6`; index avg `-0.1119` n `27`; metal avg `-0.3266` n `21`; unknown avg `157.1279` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1403`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
