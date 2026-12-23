# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T01:37:36.897525+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.87` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.3109` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.3514` n `240`; crypto_major avg `-0.5907` n `8`; equity avg `-0.6158` n `188`; fx avg `0.025` n `6`; index avg `-0.0708` n `27`; metal avg `-0.0634` n `21`; unknown avg `0.1903` n `1366`
- 1h: commodity avg `-0.0509` n `13`; crypto_alt avg `-0.3658` n `240`; crypto_major avg `-0.4722` n `8`; equity avg `-0.8065` n `188`; fx avg `-0.0134` n `6`; index avg `-0.1289` n `27`; metal avg `-0.0876` n `21`; unknown avg `1.4941` n `1354`
- 4h: commodity avg `-0.1314` n `13`; crypto_alt avg `-0.6486` n `240`; crypto_major avg `-1.3209` n `8`; equity avg `-0.4229` n `188`; fx avg `-0.0003` n `6`; index avg `-0.01` n `27`; metal avg `-0.0038` n `21`; unknown avg `397.0728` n `1335`
- 24h: commodity avg `0.6713` n `13`; crypto_alt avg `1.9026` n `240`; crypto_major avg `3.2568` n `8`; equity avg `-2.5372` n `188`; fx avg `0.0699` n `6`; index avg `-0.174` n `27`; metal avg `-0.2071` n `21`; unknown avg `5.2738` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1545`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
