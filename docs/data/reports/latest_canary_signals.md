# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T05:22:33.453596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1313` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `-0.2898` n `240`; crypto_major avg `-0.2803` n `8`; equity avg `-0.0121` n `170`; fx avg `0.0089` n `6`; index avg `0.0004` n `27`; metal avg `0.001` n `21`; unknown avg `-0.1545` n `1284`
- 1h: commodity avg `0.0023` n `13`; crypto_alt avg `-0.2492` n `240`; crypto_major avg `-0.2871` n `8`; equity avg `-0.0006` n `170`; fx avg `-0.0031` n `6`; index avg `0.0054` n `27`; metal avg `0.0058` n `21`; unknown avg `0.9366` n `1268`
- 4h: commodity avg `-0.0155` n `13`; crypto_alt avg `-0.94` n `240`; crypto_major avg `-1.1394` n `8`; equity avg `-0.2036` n `170`; fx avg `-0.0323` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0305` n `21`; unknown avg `1.1377` n `1252`
- 24h: commodity avg `0.0125` n `13`; crypto_alt avg `-0.9768` n `240`; crypto_major avg `-0.8099` n `8`; equity avg `-0.34` n `170`; fx avg `-0.033` n `6`; index avg `-0.0287` n `27`; metal avg `-0.0342` n `21`; unknown avg `5.1415` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
