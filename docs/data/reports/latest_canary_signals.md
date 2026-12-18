# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T02:22:30.245775+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.862` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7529` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0987` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.4827` n `240`; crypto_major avg `-0.67` n `8`; equity avg `-0.2453` n `170`; fx avg `0.0013` n `6`; index avg `-0.0266` n `27`; metal avg `-0.0147` n `21`; unknown avg `0.1473` n `1283`
- 1h: commodity avg `0.0362` n `13`; crypto_alt avg `-0.7707` n `240`; crypto_major avg `-1.1454` n `8`; equity avg `-0.3615` n `170`; fx avg `-0.0118` n `6`; index avg `-0.0467` n `27`; metal avg `-0.0656` n `21`; unknown avg `0.5953` n `1261`
- 4h: commodity avg `-0.0477` n `13`; crypto_alt avg `-0.9935` n `240`; crypto_major avg `-1.9277` n `8`; equity avg `-0.8622` n `170`; fx avg `-0.0194` n `6`; index avg `-0.1748` n `27`; metal avg `-0.0657` n `21`; unknown avg `1.155` n `1233`
- 24h: commodity avg `0.0517` n `13`; crypto_alt avg `2.7953` n `240`; crypto_major avg `0.2391` n `8`; equity avg `1.8888` n `170`; fx avg `-0.0883` n `6`; index avg `0.1842` n `27`; metal avg `0.2939` n `21`; unknown avg `285.5668` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1587`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.153`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1526`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
