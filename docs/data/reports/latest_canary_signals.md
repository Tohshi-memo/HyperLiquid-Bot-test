# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T16:52:26.124439+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.209` n `13`; crypto_alt avg `0.1195` n `240`; crypto_major avg `-0.1031` n `8`; equity avg `-0.0027` n `169`; fx avg `-0.0049` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0082` n `21`; unknown avg `0.7265` n `1276`
- 1h: commodity avg `-0.2612` n `13`; crypto_alt avg `0.2343` n `240`; crypto_major avg `-0.2838` n `8`; equity avg `-0.0243` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0025` n `27`; metal avg `0.0039` n `21`; unknown avg `0.8366` n `1252`
- 4h: commodity avg `-0.1982` n `13`; crypto_alt avg `0.631` n `240`; crypto_major avg `0.1607` n `8`; equity avg `0.0861` n `169`; fx avg `0.0059` n `6`; index avg `0.0015` n `27`; metal avg `0.0273` n `21`; unknown avg `1.0184` n `1245`
- 24h: commodity avg `-0.5756` n `13`; crypto_alt avg `0.8957` n `240`; crypto_major avg `2.4891` n `8`; equity avg `0.2723` n `169`; fx avg `-0.0251` n `6`; index avg `-0.0239` n `27`; metal avg `0.2105` n `21`; unknown avg `1.4504` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1312`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
