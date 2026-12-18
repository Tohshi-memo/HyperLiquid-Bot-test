# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T02:07:30.067394+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7879` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.65` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `-0.3093` n `240`; crypto_major avg `-0.5033` n `8`; equity avg `-0.0566` n `170`; fx avg `-0.0009` n `6`; index avg `-0.0047` n `27`; metal avg `-0.0572` n `21`; unknown avg `0.2378` n `1261`
- 1h: commodity avg `0.0203` n `13`; crypto_alt avg `-0.1274` n `240`; crypto_major avg `-0.3967` n `8`; equity avg `-0.2306` n `170`; fx avg `-0.0032` n `6`; index avg `-0.0476` n `27`; metal avg `0.1023` n `21`; unknown avg `0.0792` n `1263`
- 4h: commodity avg `-0.0421` n `13`; crypto_alt avg `-0.8102` n `240`; crypto_major avg `-1.7901` n `8`; equity avg `-0.7532` n `170`; fx avg `-0.0096` n `6`; index avg `-0.1401` n `27`; metal avg `-0.0022` n `21`; unknown avg `20.7555` n `1233`
- 24h: commodity avg `0.1314` n `13`; crypto_alt avg `3.3745` n `240`; crypto_major avg `1.0108` n `8`; equity avg `2.4529` n `170`; fx avg `-0.0944` n `6`; index avg `0.2469` n `27`; metal avg `0.3964` n `21`; unknown avg `285.637` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1988`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1595`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
