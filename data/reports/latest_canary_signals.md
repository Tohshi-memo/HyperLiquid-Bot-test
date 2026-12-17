# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T14:40:41.393117+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `0.0428` n `240`; crypto_major avg `0.133` n `8`; equity avg `0.72` n `170`; fx avg `0.0085` n `6`; index avg `0.0545` n `27`; metal avg `0.0385` n `21`; unknown avg `1.2525` n `1280`
- 1h: commodity avg `-0.0811` n `13`; crypto_alt avg `-0.0901` n `240`; crypto_major avg `-0.129` n `8`; equity avg `0.9434` n `170`; fx avg `-0.0614` n `6`; index avg `0.0823` n `27`; metal avg `-0.0745` n `21`; unknown avg `1.9331` n `1262`
- 4h: commodity avg `-0.1145` n `13`; crypto_alt avg `0.0926` n `240`; crypto_major avg `-0.0679` n `8`; equity avg `0.7595` n `170`; fx avg `-0.1372` n `6`; index avg `0.0249` n `27`; metal avg `0.1064` n `21`; unknown avg `1.9155` n `1246`
- 24h: commodity avg `0.4181` n `13`; crypto_alt avg `3.7531` n `240`; crypto_major avg `4.4147` n `8`; equity avg `4.3329` n `170`; fx avg `-0.216` n `6`; index avg `0.3886` n `27`; metal avg `0.7629` n `21`; unknown avg `4.6104` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1835`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.046`, n `668`, weak_sample_signal
