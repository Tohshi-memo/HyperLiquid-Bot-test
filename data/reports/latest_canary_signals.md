# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T01:07:30.552855+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.2694` n `240`; crypto_major avg `-0.1818` n `8`; equity avg `-0.0593` n `206`; fx avg `0.0005` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0002` n `21`; unknown avg `0.9149` n `1351`
- 1h: commodity avg `-0.0245` n `13`; crypto_alt avg `-0.4197` n `240`; crypto_major avg `-0.2564` n `8`; equity avg `-0.0358` n `206`; fx avg `0.0085` n `6`; index avg `0.0034` n `27`; metal avg `0.0251` n `21`; unknown avg `0.1781` n `1345`
- 4h: commodity avg `-0.0587` n `13`; crypto_alt avg `-0.4529` n `240`; crypto_major avg `-0.4666` n `8`; equity avg `0.0266` n `206`; fx avg `-0.0168` n `6`; index avg `0.0015` n `27`; metal avg `0.0003` n `21`; unknown avg `48.4257` n `1323`
- 24h: commodity avg `-0.1112` n `13`; crypto_alt avg `-1.7061` n `240`; crypto_major avg `-1.2694` n `8`; equity avg `0.3177` n `203`; fx avg `-0.0085` n `6`; index avg `-0.0125` n `27`; metal avg `0.0299` n `21`; unknown avg `101.5023` n `1079`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
