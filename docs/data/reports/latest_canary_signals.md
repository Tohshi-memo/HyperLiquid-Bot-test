# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T01:52:27.116486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1277` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0197` n `13`; crypto_alt avg `0.0228` n `240`; crypto_major avg `-0.024` n `8`; equity avg `0.415` n `169`; fx avg `-0.0021` n `6`; index avg `0.0599` n `27`; metal avg `0.0525` n `21`; unknown avg `1.059` n `1272`
- 1h: commodity avg `0.0159` n `13`; crypto_alt avg `0.3179` n `240`; crypto_major avg `-0.0019` n `8`; equity avg `0.2439` n `169`; fx avg `0.0209` n `6`; index avg `0.009` n `27`; metal avg `0.1913` n `21`; unknown avg `-0.1778` n `1256`
- 4h: commodity avg `-0.0518` n `13`; crypto_alt avg `-0.5454` n `240`; crypto_major avg `-1.0876` n `8`; equity avg `0.3507` n `169`; fx avg `0.0033` n `6`; index avg `0.0401` n `27`; metal avg `0.096` n `21`; unknown avg `40.2593` n `1236`
- 24h: commodity avg `-1.0124` n `13`; crypto_alt avg `0.6926` n `240`; crypto_major avg `-1.1138` n `8`; equity avg `1.0703` n `169`; fx avg `0.0223` n `6`; index avg `-0.1117` n `27`; metal avg `-0.0517` n `21`; unknown avg `16.5978` n `1004`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
