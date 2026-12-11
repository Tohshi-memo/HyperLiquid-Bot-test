# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T15:37:28.017008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3868` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0145` n `13`; crypto_alt avg `0.0268` n `240`; crypto_major avg `0.1648` n `8`; equity avg `0.2198` n `169`; fx avg `0.0061` n `6`; index avg `0.0258` n `27`; metal avg `0.06` n `21`; unknown avg `0.0834` n `1273`
- 1h: commodity avg `-0.168` n `13`; crypto_alt avg `0.1646` n `240`; crypto_major avg `0.2931` n `8`; equity avg `0.8438` n `169`; fx avg `-0.021` n `6`; index avg `0.0897` n `27`; metal avg `-0.0837` n `21`; unknown avg `1.0534` n `1259`
- 4h: commodity avg `-0.4864` n `13`; crypto_alt avg `-0.7233` n `240`; crypto_major avg `-1.3546` n `8`; equity avg `-0.3699` n `169`; fx avg `-0.0638` n `6`; index avg `0.0322` n `27`; metal avg `-0.381` n `21`; unknown avg `11.2442` n `1247`
- 24h: commodity avg `-1.4405` n `13`; crypto_alt avg `-1.6926` n `240`; crypto_major avg `-3.0387` n `8`; equity avg `-1.722` n `169`; fx avg `-0.0763` n `6`; index avg `-0.2175` n `27`; metal avg `-0.5152` n `21`; unknown avg `5.5903` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
