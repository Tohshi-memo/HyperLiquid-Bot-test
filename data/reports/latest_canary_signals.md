# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T05:22:45.804117+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2575` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0402` n `13`; crypto_alt avg `-0.1552` n `240`; crypto_major avg `-0.1029` n `8`; equity avg `-0.0442` n `170`; fx avg `-0.0044` n `6`; index avg `0.0025` n `27`; metal avg `0.0428` n `21`; unknown avg `-0.1694` n `1279`
- 1h: commodity avg `-0.0158` n `13`; crypto_alt avg `-0.3063` n `240`; crypto_major avg `-0.3174` n `8`; equity avg `-0.2264` n `170`; fx avg `-0.0101` n `6`; index avg `-0.0146` n `27`; metal avg `0.0283` n `21`; unknown avg `-0.3085` n `1261`
- 4h: commodity avg `-0.0286` n `13`; crypto_alt avg `-0.9362` n `240`; crypto_major avg `-1.2723` n `8`; equity avg `-0.5594` n `170`; fx avg `-0.0083` n `6`; index avg `-0.0148` n `27`; metal avg `-0.1844` n `21`; unknown avg `5.6815` n `1243`
- 24h: commodity avg `-0.1536` n `13`; crypto_alt avg `1.4075` n `240`; crypto_major avg `-0.1307` n `8`; equity avg `1.6034` n `170`; fx avg `-0.0791` n `6`; index avg `0.2496` n `27`; metal avg `0.0796` n `21`; unknown avg `512.9776` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1445`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
