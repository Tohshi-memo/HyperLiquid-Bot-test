# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T14:22:27.712104+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0308` n `13`; crypto_alt avg `0.0298` n `240`; crypto_major avg `0.1362` n `8`; equity avg `0.1032` n `169`; fx avg `0.0013` n `6`; index avg `0.0074` n `27`; metal avg `0.0121` n `21`; unknown avg `0.1093` n `1277`
- 1h: commodity avg `0.0288` n `13`; crypto_alt avg `0.1938` n `240`; crypto_major avg `0.2847` n `8`; equity avg `0.1481` n `169`; fx avg `-0.0003` n `6`; index avg `0.0164` n `27`; metal avg `0.0184` n `21`; unknown avg `0.0088` n `1261`
- 4h: commodity avg `0.0175` n `13`; crypto_alt avg `-0.0542` n `240`; crypto_major avg `0.4513` n `8`; equity avg `0.2447` n `169`; fx avg `0.0087` n `6`; index avg `0.015` n `27`; metal avg `0.0177` n `21`; unknown avg `167.3198` n `1229`
- 24h: commodity avg `-0.4203` n `13`; crypto_alt avg `-0.0653` n `240`; crypto_major avg `2.0438` n `8`; equity avg `0.6251` n `169`; fx avg `-0.0694` n `6`; index avg `0.1436` n `27`; metal avg `0.0712` n `21`; unknown avg `0.5232` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1667`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
