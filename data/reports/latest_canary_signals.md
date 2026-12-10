# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T15:22:36.509963+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0281` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.059` n `13`; crypto_alt avg `0.4002` n `240`; crypto_major avg `0.4142` n `8`; equity avg `-0.2685` n `169`; fx avg `-0.004` n `6`; index avg `-0.046` n `27`; metal avg `0.0032` n `21`; unknown avg `0.0887` n `1272`
- 1h: commodity avg `-0.02` n `13`; crypto_alt avg `-0.445` n `240`; crypto_major avg `-1.0395` n `8`; equity avg `-0.0151` n `169`; fx avg `-0.026` n `6`; index avg `-0.0114` n `27`; metal avg `-0.2135` n `21`; unknown avg `-0.1892` n `1260`
- 4h: commodity avg `0.5669` n `13`; crypto_alt avg `-0.531` n `240`; crypto_major avg `-0.6643` n `8`; equity avg `-0.9432` n `169`; fx avg `-0.0965` n `6`; index avg `-0.1322` n `27`; metal avg `-0.4036` n `21`; unknown avg `387.5847` n `1246`
- 24h: commodity avg `-0.002` n `13`; crypto_alt avg `-1.5265` n `240`; crypto_major avg `-3.8037` n `8`; equity avg `-1.308` n `169`; fx avg `-0.1385` n `6`; index avg `-0.1741` n `27`; metal avg `-0.5919` n `21`; unknown avg `76.2005` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1532`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
