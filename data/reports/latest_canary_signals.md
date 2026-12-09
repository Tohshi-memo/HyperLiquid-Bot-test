# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T20:52:35.357260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.1` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0038` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1324` n `13`; crypto_alt avg `0.925` n `240`; crypto_major avg `0.9393` n `8`; equity avg `1.0713` n `169`; fx avg `0.0115` n `6`; index avg `0.1456` n `27`; metal avg `0.5251` n `21`; unknown avg `2.1568` n `1268`
- 1h: commodity avg `0.0229` n `13`; crypto_alt avg `0.4707` n `240`; crypto_major avg `0.7605` n `8`; equity avg `0.4173` n `169`; fx avg `0.0194` n `6`; index avg `0.0732` n `27`; metal avg `0.5429` n `21`; unknown avg `41.5597` n `1228`
- 4h: commodity avg `0.0886` n `13`; crypto_alt avg `-0.8901` n `240`; crypto_major avg `-0.9837` n `8`; equity avg `-0.0466` n `169`; fx avg `0.0223` n `6`; index avg `0.0201` n `27`; metal avg `0.3742` n `21`; unknown avg `15.3607` n `1226`
- 24h: commodity avg `-0.2006` n `13`; crypto_alt avg `-0.32` n `240`; crypto_major avg `2.7263` n `8`; equity avg `1.4683` n `169`; fx avg `0.1133` n `6`; index avg `0.0929` n `27`; metal avg `0.6495` n `21`; unknown avg `4.3277` n `1062`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
