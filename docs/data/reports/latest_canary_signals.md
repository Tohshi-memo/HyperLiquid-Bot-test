# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T02:11:55.933266+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7622` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6771` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `-0.4086` n `240`; crypto_major avg `-0.5507` n `8`; equity avg `-0.177` n `170`; fx avg `-0.0053` n `6`; index avg `-0.0247` n `27`; metal avg `-0.1296` n `21`; unknown avg `0.2906` n `1261`
- 1h: commodity avg `0.0101` n `13`; crypto_alt avg `-0.2273` n `240`; crypto_major avg `-0.4441` n `8`; equity avg `-0.3507` n `170`; fx avg `-0.0076` n `6`; index avg `-0.0674` n `27`; metal avg `0.0295` n `21`; unknown avg `0.0937` n `1263`
- 4h: commodity avg `-0.0523` n `13`; crypto_alt avg `-0.9088` n `240`; crypto_major avg `-1.8368` n `8`; equity avg `-0.8728` n `170`; fx avg `-0.0139` n `6`; index avg `-0.1597` n `27`; metal avg `-0.0746` n `21`; unknown avg `20.9223` n `1233`
- 24h: commodity avg `0.1211` n `13`; crypto_alt avg `3.2716` n `240`; crypto_major avg `0.9623` n `8`; equity avg `2.3272` n `170`; fx avg `-0.0987` n `6`; index avg `0.2267` n `27`; metal avg `0.3229` n `21`; unknown avg `285.6076` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1595`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.158`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
