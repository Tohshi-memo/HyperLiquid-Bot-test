# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T23:52:39.246157+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0374` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.8074` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.788` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1447` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0428` n `13`; crypto_alt avg `-0.1222` n `240`; crypto_major avg `0.0463` n `8`; equity avg `-0.1109` n `169`; fx avg `0.0109` n `6`; index avg `-0.0232` n `27`; metal avg `-0.0083` n `21`; unknown avg `8.15` n `1278`
- 1h: commodity avg `-0.0567` n `13`; crypto_alt avg `-0.8692` n `240`; crypto_major avg `-1.2222` n `8`; equity avg `-0.5324` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0775` n `27`; metal avg `-0.0912` n `21`; unknown avg `2.2432` n `1258`
- 4h: commodity avg `0.0314` n `13`; crypto_alt avg `-1.0025` n `240`; crypto_major avg `-2.006` n `8`; equity avg `-1.1959` n `169`; fx avg `-0.0285` n `6`; index avg `-0.1986` n `27`; metal avg `-0.218` n `21`; unknown avg `2.5381` n `1208`
- 24h: commodity avg `-0.3124` n `13`; crypto_alt avg `-0.5591` n `240`; crypto_major avg `-1.0596` n `8`; equity avg `-1.5316` n `169`; fx avg `0.2354` n `6`; index avg `-0.3657` n `27`; metal avg `0.319` n `21`; unknown avg `0.6193` n `1129`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.161`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
