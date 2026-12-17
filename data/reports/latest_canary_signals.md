# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T23:37:31.575002+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.5655` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.3567` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.348` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `-1.7096` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6104` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.013` n `13`; crypto_alt avg `-0.7405` n `240`; crypto_major avg `-0.9695` n `8`; equity avg `-0.3774` n `170`; fx avg `0.0026` n `6`; index avg `-0.062` n `27`; metal avg `0.0217` n `21`; unknown avg `1.5561` n `1279`
- 1h: commodity avg `-0.0755` n `13`; crypto_alt avg `-1.1846` n `240`; crypto_major avg `-1.72` n `8`; equity avg `-0.7876` n `170`; fx avg `-0.0031` n `6`; index avg `-0.1096` n `27`; metal avg `-0.0104` n `21`; unknown avg `4.4639` n `1245`
- 4h: commodity avg `0.0483` n `13`; crypto_alt avg `-1.7082` n `240`; crypto_major avg `-2.5172` n `8`; equity avg `-1.7948` n `170`; fx avg `0.0149` n `6`; index avg `-0.1605` n `27`; metal avg `-0.1692` n `21`; unknown avg `5.2936` n `1197`
- 24h: commodity avg `0.2223` n `13`; crypto_alt avg `3.7896` n `240`; crypto_major avg `2.7352` n `8`; equity avg `2.7693` n `170`; fx avg `-0.1149` n `6`; index avg `0.2983` n `27`; metal avg `0.5262` n `21`; unknown avg `289.4398` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1867`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1667`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
