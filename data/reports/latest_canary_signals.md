# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T01:52:30.562018+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5533` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3938` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0128` n `13`; crypto_alt avg `0.0506` n `240`; crypto_major avg `-0.1325` n `8`; equity avg `0.193` n `170`; fx avg `-0.0415` n `6`; index avg `0.0169` n `27`; metal avg `0.0507` n `21`; unknown avg `-0.1525` n `1281`
- 1h: commodity avg `-0.0237` n `13`; crypto_alt avg `0.1033` n `240`; crypto_major avg `0.1476` n `8`; equity avg `-0.312` n `170`; fx avg `0.0202` n `6`; index avg `-0.0579` n `27`; metal avg `0.0731` n `21`; unknown avg `0.233` n `1263`
- 4h: commodity avg `0.0236` n `13`; crypto_alt avg `-0.5251` n `240`; crypto_major avg `-1.511` n `8`; equity avg `-0.6354` n `170`; fx avg `-0.0094` n `6`; index avg `-0.1172` n `27`; metal avg `0.0423` n `21`; unknown avg `1.951` n `1229`
- 24h: commodity avg `0.1508` n `13`; crypto_alt avg `3.7849` n `240`; crypto_major avg `1.5231` n `8`; equity avg `2.8097` n `170`; fx avg `-0.108` n `6`; index avg `0.2868` n `27`; metal avg `0.5532` n `21`; unknown avg `286.4996` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.2012`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1647`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1607`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
