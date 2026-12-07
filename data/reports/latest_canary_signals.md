# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T13:37:27.353511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.6851` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.6556` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.4641` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0668` n `13`; crypto_alt avg `0.223` n `240`; crypto_major avg `0.1143` n `8`; equity avg `0.0453` n `169`; fx avg `0.0069` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0154` n `21`; unknown avg `171.8497` n `1270`
- 1h: commodity avg `-0.028` n `13`; crypto_alt avg `-0.4869` n `240`; crypto_major avg `-1.0511` n `8`; equity avg `-0.5329` n `169`; fx avg `-0.0025` n `6`; index avg `-0.0542` n `27`; metal avg `0.0099` n `21`; unknown avg `1.3579` n `1258`
- 4h: commodity avg `-0.1909` n `13`; crypto_alt avg `-1.5804` n `240`; crypto_major avg `-2.8465` n `8`; equity avg `-1.8938` n `169`; fx avg `0.0059` n `6`; index avg `-0.1614` n `27`; metal avg `-0.3824` n `21`; unknown avg `0.9325` n `1242`
- 24h: commodity avg `-0.2666` n `13`; crypto_alt avg `0.917` n `240`; crypto_major avg `0.7643` n `8`; equity avg `-1.9945` n `169`; fx avg `-0.063` n `6`; index avg `-0.124` n `27`; metal avg `-0.2554` n `21`; unknown avg `3.3745` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1307`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
