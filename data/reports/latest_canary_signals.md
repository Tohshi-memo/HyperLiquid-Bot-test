# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T01:52:28.468027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3472` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0698` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0215` n `13`; crypto_alt avg `-0.6012` n `240`; crypto_major avg `-0.7068` n `8`; equity avg `-0.8509` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0876` n `27`; metal avg `-0.1491` n `21`; unknown avg `3.5603` n `1274`
- 1h: commodity avg `-0.2234` n `13`; crypto_alt avg `-1.0195` n `240`; crypto_major avg `-1.2822` n `8`; equity avg `-2.2125` n `169`; fx avg `0.0466` n `6`; index avg `-0.2124` n `27`; metal avg `-0.6341` n `21`; unknown avg `6.0193` n `1254`
- 4h: commodity avg `-0.2748` n `13`; crypto_alt avg `-1.0817` n `240`; crypto_major avg `-1.6079` n `8`; equity avg `-2.1178` n `169`; fx avg `-0.0171` n `6`; index avg `-0.2607` n `27`; metal avg `-0.7963` n `21`; unknown avg `5.563` n `1182`
- 24h: commodity avg `-0.3936` n `13`; crypto_alt avg `-0.424` n `240`; crypto_major avg `1.3075` n `8`; equity avg `0.6777` n `169`; fx avg `0.0979` n `6`; index avg `-0.0644` n `27`; metal avg `0.0037` n `21`; unknown avg `156.9505` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
