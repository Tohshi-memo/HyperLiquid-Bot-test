# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T02:52:41.843903+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.144` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.12` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.08` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.73` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.2709` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0368` n `13`; crypto_alt avg `0.2327` n `240`; crypto_major avg `0.4105` n `8`; equity avg `0.185` n `188`; fx avg `-0.0072` n `6`; index avg `0.014` n `27`; metal avg `-0.0534` n `21`; unknown avg `1.7424` n `1372`
- 1h: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.2659` n `240`; crypto_major avg `-0.1746` n `8`; equity avg `-0.1742` n `188`; fx avg `-0.023` n `6`; index avg `-0.0177` n `27`; metal avg `0.0107` n `21`; unknown avg `2.1046` n `1350`
- 4h: commodity avg `0.0204` n `13`; crypto_alt avg `-2.5473` n `240`; crypto_major avg `-3.1236` n `8`; equity avg `-0.8527` n `188`; fx avg `-0.0119` n `6`; index avg `-0.0436` n `27`; metal avg `-0.0036` n `21`; unknown avg `5.9693` n `1340`
- 24h: commodity avg `0.5592` n `13`; crypto_alt avg `0.5401` n `240`; crypto_major avg `1.9001` n `8`; equity avg `-2.4661` n `188`; fx avg `0.0196` n `6`; index avg `-0.1787` n `27`; metal avg `-0.1005` n `21`; unknown avg `4.2086` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
