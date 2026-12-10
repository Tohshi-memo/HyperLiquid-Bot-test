# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T03:37:31.000623+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2958` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.0102` n `240`; crypto_major avg `-0.0544` n `8`; equity avg `0.0808` n `169`; fx avg `0.0022` n `6`; index avg `0.0082` n `27`; metal avg `0.0089` n `21`; unknown avg `0.0202` n `1274`
- 1h: commodity avg `-0.0337` n `13`; crypto_alt avg `0.4664` n `240`; crypto_major avg `0.2312` n `8`; equity avg `0.3464` n `169`; fx avg `0.0127` n `6`; index avg `0.0476` n `27`; metal avg `0.1833` n `21`; unknown avg `0.8124` n `1260`
- 4h: commodity avg `-0.224` n `13`; crypto_alt avg `-0.1641` n `240`; crypto_major avg `-1.4373` n `8`; equity avg `-1.7056` n `169`; fx avg `-0.0264` n `6`; index avg `-0.1415` n `27`; metal avg `-0.4744` n `21`; unknown avg `4.4346` n `1234`
- 24h: commodity avg `-0.3308` n `13`; crypto_alt avg `1.7934` n `240`; crypto_major avg `3.4324` n `8`; equity avg `2.549` n `169`; fx avg `0.0904` n `6`; index avg `0.1354` n `27`; metal avg `0.1022` n `21`; unknown avg `153.3906` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1388`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
