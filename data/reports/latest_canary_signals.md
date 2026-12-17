# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T23:02:49.436905+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1483` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0064` n `13`; crypto_alt avg `-0.2722` n `240`; crypto_major avg `-0.3649` n `8`; equity avg `-0.1554` n `170`; fx avg `0.006` n `6`; index avg `-0.0183` n `27`; metal avg `0.023` n `21`; unknown avg `0.6069` n `1249`
- 1h: commodity avg `-0.0162` n `13`; crypto_alt avg `-0.5987` n `240`; crypto_major avg `-0.6952` n `8`; equity avg `-0.4545` n `170`; fx avg `0.0121` n `6`; index avg `-0.0472` n `27`; metal avg `-0.0136` n `21`; unknown avg `20.4681` n `1247`
- 4h: commodity avg `0.1049` n `13`; crypto_alt avg `-0.7165` n `240`; crypto_major avg `-1.2124` n `8`; equity avg `-1.1118` n `170`; fx avg `0.0281` n `6`; index avg `-0.0641` n `27`; metal avg `-0.0541` n `21`; unknown avg `0.8544` n `1199`
- 24h: commodity avg `0.2778` n `13`; crypto_alt avg `4.8579` n `240`; crypto_major avg `4.0333` n `8`; equity avg `3.3264` n `170`; fx avg `-0.1161` n `6`; index avg `0.3587` n `27`; metal avg `0.5957` n `21`; unknown avg `287.7964` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
