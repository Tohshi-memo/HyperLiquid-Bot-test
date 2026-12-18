# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T06:22:46.372049+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0316` n `13`; crypto_alt avg `0.1845` n `240`; crypto_major avg `0.3085` n `8`; equity avg `0.1858` n `170`; fx avg `-0.0154` n `6`; index avg `0.024` n `27`; metal avg `0.0533` n `21`; unknown avg `0.0725` n `1281`
- 1h: commodity avg `-0.02` n `13`; crypto_alt avg `0.3506` n `240`; crypto_major avg `0.6322` n `8`; equity avg `-0.0015` n `170`; fx avg `-0.0044` n `6`; index avg `-0.0189` n `27`; metal avg `0.0224` n `21`; unknown avg `1.3887` n `1243`
- 4h: commodity avg `-0.0847` n `13`; crypto_alt avg `0.1817` n `240`; crypto_major avg `0.5019` n `8`; equity avg `-0.2007` n `170`; fx avg `-0.0009` n `6`; index avg `0.0131` n `27`; metal avg `-0.0968` n `21`; unknown avg `5.6076` n `1227`
- 24h: commodity avg `-0.1488` n `13`; crypto_alt avg `1.8256` n `240`; crypto_major avg `0.3869` n `8`; equity avg `1.3758` n `170`; fx avg `-0.0528` n `6`; index avg `0.2021` n `27`; metal avg `0.0435` n `21`; unknown avg `514.8584` n `1094`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
