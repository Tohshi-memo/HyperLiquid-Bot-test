# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T03:22:37.875376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3561` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `0.0567` n `240`; crypto_major avg `0.1633` n `8`; equity avg `0.0701` n `170`; fx avg `0.0195` n `6`; index avg `0.014` n `27`; metal avg `0.021` n `21`; unknown avg `0.4941` n `1279`
- 1h: commodity avg `0.0225` n `13`; crypto_alt avg `-0.0287` n `240`; crypto_major avg `-0.0716` n `8`; equity avg `0.0884` n `170`; fx avg `0.0424` n `6`; index avg `0.0359` n `27`; metal avg `-0.1046` n `21`; unknown avg `1.9319` n `1261`
- 4h: commodity avg `0.0287` n `13`; crypto_alt avg `-0.5853` n `240`; crypto_major avg `-1.4353` n `8`; equity avg `-0.3103` n `170`; fx avg `0.0236` n `6`; index avg `-0.0792` n `27`; metal avg `-0.1304` n `21`; unknown avg `0.8116` n `1243`
- 24h: commodity avg `-0.1218` n `13`; crypto_alt avg `2.2252` n `240`; crypto_major avg `0.1824` n `8`; equity avg `2.1596` n `170`; fx avg `-0.0512` n `6`; index avg `0.2544` n `27`; metal avg `0.119` n `21`; unknown avg `285.4375` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1573`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
