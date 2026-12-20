# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T14:23:44.518126+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1633` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.0325` n `240`; crypto_major avg `0.0443` n `8`; equity avg `-0.0032` n `170`; fx avg `-0.0033` n `6`; index avg `0.0006` n `27`; metal avg `0.0034` n `21`; unknown avg `0.9355` n `1287`
- 1h: commodity avg `-0.0095` n `13`; crypto_alt avg `-0.3439` n `240`; crypto_major avg `-1.171` n `8`; equity avg `-0.1382` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0077` n `27`; metal avg `0.0027` n `21`; unknown avg `2.0952` n `1271`
- 4h: commodity avg `0.0412` n `13`; crypto_alt avg `0.3612` n `240`; crypto_major avg `0.2772` n `8`; equity avg `0.0592` n `170`; fx avg `0.0166` n `6`; index avg `0.0058` n `27`; metal avg `0.018` n `21`; unknown avg `1.5957` n `1257`
- 24h: commodity avg `0.0498` n `13`; crypto_alt avg `-0.6759` n `240`; crypto_major avg `-0.6533` n `8`; equity avg `-0.5314` n `170`; fx avg `-0.0023` n `6`; index avg `-0.0354` n `27`; metal avg `-0.0111` n `21`; unknown avg `0.8569` n `984`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
