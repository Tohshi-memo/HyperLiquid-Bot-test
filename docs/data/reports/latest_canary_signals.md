# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T12:07:45.584528+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0036` n `13`; crypto_alt avg `0.0454` n `240`; crypto_major avg `0.0655` n `8`; equity avg `0.0083` n `198`; fx avg `0.0003` n `6`; index avg `0.0022` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.0091` n `1344`
- 1h: commodity avg `0.0006` n `13`; crypto_alt avg `-0.0885` n `240`; crypto_major avg `-0.1928` n `8`; equity avg `-0.0054` n `198`; fx avg `-0.0049` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0008` n `21`; unknown avg `-0.3808` n `1344`
- 4h: commodity avg `-0.0299` n `13`; crypto_alt avg `0.0083` n `240`; crypto_major avg `0.2414` n `8`; equity avg `0.0562` n `198`; fx avg `-0.0096` n `6`; index avg `0.0044` n `27`; metal avg `0.0123` n `21`; unknown avg `7.0282` n `1338`
- 24h: commodity avg `-0.0574` n `13`; crypto_alt avg `-1.5355` n `240`; crypto_major avg `-2.1153` n `8`; equity avg `-0.2628` n `198`; fx avg `0.0227` n `6`; index avg `-0.0364` n `27`; metal avg `0.0159` n `21`; unknown avg `8.5489` n `1045`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
