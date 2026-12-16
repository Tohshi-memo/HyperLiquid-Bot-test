# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T00:52:27.734202+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0687` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-1.8917` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.83` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0666` n `13`; crypto_alt avg `-0.2665` n `240`; crypto_major avg `-0.4569` n `8`; equity avg `0.0176` n `169`; fx avg `-0.0252` n `6`; index avg `0.0078` n `27`; metal avg `0.0512` n `21`; unknown avg `3.2987` n `1278`
- 1h: commodity avg `0.0929` n `13`; crypto_alt avg `0.1897` n `240`; crypto_major avg `-0.0921` n `8`; equity avg `-0.199` n `169`; fx avg `0.1199` n `6`; index avg `-0.0177` n `27`; metal avg `0.0549` n `21`; unknown avg `14.6005` n `1250`
- 4h: commodity avg `0.0976` n `13`; crypto_alt avg `-0.7691` n `240`; crypto_major avg `-1.9711` n `8`; equity avg `-1.0895` n `169`; fx avg `0.0893` n `6`; index avg `-0.1411` n `27`; metal avg `-0.0794` n `21`; unknown avg `3.1261` n `1214`
- 24h: commodity avg `-0.1654` n `13`; crypto_alt avg `0.0572` n `240`; crypto_major avg `-0.9996` n `8`; equity avg `-1.6102` n `169`; fx avg `0.2908` n `6`; index avg `-0.3083` n `27`; metal avg `0.2341` n `21`; unknown avg `44.688` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1412`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1337`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
